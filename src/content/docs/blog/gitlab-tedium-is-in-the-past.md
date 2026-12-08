---
title: GitLab Tedium Is in the Past
date: 2026-12-04
authors:
  name: Bennett Moore
  title: Software Engineer
  picture: https://avatars.githubusercontent.com/u/120052232?s=400&u=0c610467b3f8295f904f0c81c97214217def6020&v=4
---

As mentioned [in other posts](/blog/2025-in-review), our team has downsized over the past few years. However, our workload as a team has actually _grown_ significantly since 2024, both with new customer projects and with new MRX hardware products requiring software support. As a result, we have explored various avenues to improve developer productivity and throughput, such as better documentation, more optimized CI, and internal tools, and **automation**, with the overarching goal of enabling a smaller team to **get more done** (not affiliated with [Home Depot](https://corporate.homedepot.com/news/company/how-doers-get-more-done)).

One focus where we have made significant progress in recent months is automation of a lot of the tedium of GitLab project management. We've done this using two main tools: [`gitlab-triage`](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage) and [`gitlabform`](https://gitlabform.github.io/gitlabform/). While the source code for our automations is private, I want to explain at a general level how we've been using each one and show some concrete examples of how powerful automations can be.

## Automated Triage Policies

**Triage**, in the software engineering world, is [the process of assessing, categorizing, and prioritizing work](https://arxiv.org/html/2511.08607v1). The goal is straightforward: ensure that development of a project continues moving in the right direction as efficiently as possible.

In practice, triage takes a _lot_ of time, and it scales with the size of the project. If your project is just a little internal Go tool for some specific task, the triage workload will be next to nothing. However, in a large project with active customers, support requirements, issue backlogs, and multiple developers, triage quickly becomes a large job, and we were starting to feel the strain of the latter...

Until we started building with [`gitlab-triage`](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage).

It's not a perfect tool (there are none), and it doesn't do _everything_ for our team--but it has empowered us to both automate the tedious smaller tasks and implement larger automations that were previously unreachable.

### Defining Policies

At a basic level, `gitlab-triage` allows you to define declarative [**policies**](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage/#what-is-a-triage-policy) comprised of [**conditions**](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage/#conditions-field) and [**actions**](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage/#actions-field). If the conditions are met, then the action will be taken. The tool includes a lot of prebuilt conditions that can be used, such as labels, work item status, and last updated date; it also includes prebuilt actions like adding/removing labels, adding comments, and even creating new issues. An example policy might look like this:

```yaml
.most_recent_limits: &most_recent_limits
  most_recent: 50

resource_rules:
  issues:
    rules:
      - name: Remind issue owners to complete planning issues
        conditions:
          state: opened
          # Narrow issues to the current date range in the Ruby condition below.
          iteration: any
          work_item_status: Planning
          forbidden_labels:
            - triage-bot::flagged
          ruby: current_iteration?
        limits:
          <<: *most_recent_limits
        actions:
          # Label added so that the bot doesn't flag
          labels:
            - triage-bot::flagged
          comment: |
            **TRIAGE:** @#{assignee_or_author} please add a description to this issue, then move its status to **To do**.
```

This policy helps ensure that issues needing more planning do not get left behind. If an issue has the Planning status and is in the current iteration, then the assignee needs to make sure a plan is developed so that implementation can happen. We use weekly iterations, so it's important to develop plans early in the week to avoid blocking implementation later in the week.

---

Now, this policy mostly uses built-in conditions and actions, but you may notice the `ruby: current_iteration?` condition and the `#{assignee_or_author}` variable in the comment action. Those are examples of what makes `gitlab-triage` so powerful: its **extensibility**.

In addition to the pre-built [conditions](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage/#conditions-field) and [actions](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage/#actions-field), `gitlab-triage` allows you to define and import custom Ruby code. The [`conditions.ruby`](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage/#ruby-condition) field accepts any Ruby statement that evaluates to a boolean, and [`actions.comment`](https://gitlab.com/gitlab-org/ruby/gems/gitlab-triage/#comment-action) allows for Ruby interpolation via the `#{}` syntax, which can then be combined with GitLab's [quick actions](https://docs.gitlab.com/user/project/quick_actions/) to do something completely custom.

For this policy (which is a real policy from our `triage-ops` repo), we defined some Ruby helpers:

```ruby
def current_iteration?(today: Date.today)
  iteration = resource[:iteration]
  return false unless iteration.is_a?(Hash)

  start_date = iteration[:start_date]
  due_date = iteration[:due_date]
  return false unless start_date && due_date

  today.between?(Date.iso8601(start_date), Date.iso8601(due_date))
end

def assignee_or_author
  resource.dig(:assignees, 0, :username) || author
end
```

The `current_iteration` function determines whether the given work item is part of the current iteration by checking the assigned iteration's dates against the current dates. The `assignee_or_author` function figures out who should be tagged in the triage comment: the first assignee, if one exists, or the issue author as a fallback.

This policy would not have been possible if `gitlab-triage` only allowed policies to be defined with the built-in conditions and actions, but with Ruby helpers you can do pretty much anything. We have policies ranging in complexity from assigning `type::` labels based on Conventional Commit prefix all the way to removing bots from MR assignees and reviewers based on a heuristic for bot user IDs. These are all things that we previously did manually. As mentioned, we use [Conventional Commit type labels](https://gitlab.com/groups/mrs-electronics/-/wikis/conventional-commit) to categorize work; in the past, devs had to assign these labels themselves (which inevitably caused things to get missed), but now [`@mrx-triage-bot`](https://gitlab.com/mrx-triage-bot) does it for us automatically and consistently within 3 minutes of an issue or MR being updated.

### Policy Schedules

So we have a bunch of policies...but how are they **run**?

If you're anything like me, you spend inordinate amounts of time browsing through GitLab's documentation and internal projects, looking for ways to improve; and in one such deep rabbit hole, I discovered <https://gitlab.com/gitlab-org/quality/triage-ops>, which became the inspiration for our entire triage-automation system.

GitLab's system is (of course) much more advanced than ours. They developed `gitlab-triage` and use it for scheduled policies, but they also developed a realtime event-based triage engine that processes events all over their organization as soon as they happen. However, many of the concepts seemed applicable, and I knew that our automation system didn't need to be nearly on the scale of theirs to be extremely effective.

The key takeaway I had from GitLab's automated triage system was that being able to run policies on different **schedules** would be extremely powerful. Some policies, like labelers, need to run almost instantaneously; a labeler that only ran once a day would not be very useful for PMs trying to view work items by category. However, some policies, like flagging issues that have not been touched in months, can be run at much lower frequencies.

---

Our setup started out simple, but has grown more powerful over time. We have four pipeline schedules: `realtime`, `daily`, `weekly`, and `monthly`, each of which triggers a GitLab CI/CD pipeline with a `schedule_type` input to identify which schedule is running. Our CI config contains a template that generates a child pipeline based on a hardcoded list of policies for that schedule:

```yaml
# ci/triage/schedules/daily.yml
include:
  - local: '/ci/triage/template/gitlab-triage.yml'
    inputs:
      job_name: 'triage: sched/daily'
      policies:
        - 'deadlines/milestone_due_soon'
        - 'planning/planning_reminder'
        - 'code_review/assign_unassigned_merge_requests'

# example of the generated pipeline
stages:
- triage
'triage: group':
  stage: triage
  image: "$CI_REGISTRY_IMAGE/triage:latest"
  tags:
  - bot
  retry:
    max: 2
    when:
    - runner_system_failure
    - runner_external_dependency_failure
  script:
  - POLICIES_FILE=policies/deadlines/milestone_due_soon.yml ./ci/triage/template/run_gitlab_triage.sh
  - POLICIES_FILE=policies/planning/planning_reminder.yml ./ci/triage/template/run_gitlab_triage.sh
  - POLICIES_FILE=policies/code_review/assign_unassigned_merge_requests.yml ./ci/triage/template/run_gitlab_triage.sh
  variables:
    TRIAGE_SOURCE: group
    DRY_RUN: 'false'
    DEBUG: 'false'
    HELPERS_FILE: "./src/triage.rb"
  parallel:
    matrix:
    - GROUP_ID:
      # list of subgroups in our GitLab namespace to run triage on (we avoid running on the top-level namespace to save on compute because not all subgroups have projects in active development)
  resource_group: group-$GROUP_ID
```

The pipelines take advantage of a lot of advanced GitLab CI features: [dynamic downstream pipelines](https://docs.gitlab.com/ci/pipelines/downstream_pipelines/#dynamic-child-pipelines), [job matrixing](https://docs.gitlab.com/ci/yaml/matrix_expressions/), [resource groups](https://docs.gitlab.com/ci/resource_groups/), [dynamic `include`s](https://docs.gitlab.com/ci/yaml/includes/#use-rules-with-include), and so on. But the overall idea is pretty simple: find the policies for the given schedule and run each one on each configured subgroup. Underneath all the pipeline configuration, the custom Docker image, and the runner script is the following command that does the real work:

```bash
gitlab-triage "${gitlab_triage_args[@]}"
```

There is a lot of complexity that defines what the arguments are, but the end result is to run the `gitlab-triage` tool.

### External Policies

This system as-is has been a revelation for our team. So many of the tedious tasks we used to be responsible for have now been handed off to the triage bot, which is even more of a time-saver given our team's AI-powered exponential increase in development throughput. But, as soon as we got the engine working, I immediately had an idea for further tinkering.

All of the policies defined in our `triage-ops` project are applied globally; there is no way within the CI config to say "this policy is only enabled for this subgroup or project". And, even if there was, that would be a suboptimal solution because the policy definitions would defined outside the project(s) they run on and thus be not immediately obvious to developers (and agents).

Could we come up with an **extension** to our engine that allowed projects and groups to define their own focused policies to be executed by the central runner? For me, the core constraint was that I wanted those project-specific policies to stay **declarative**, only defining the YAML and Ruby helpers, while harnessing the scheduling, orchestration, and global Ruby helpers from the central engine.

---

The solution turned out to be **external policy bundles**. Now, `triage-ops` allows projects and groups all over our organization to define their own policy bundles, with custom Ruby helpers and everything. Projects put the bundle in `.gitlab/triage`, and groups put the bundle in a dedicated `triage-ops` project. The central engine has a simple "registry" of active bundles defined in a CI/CD file-type variable so that no bundle can ever be executed without first being explicitly approved by a maintainer.

We are just starting to use this system, but it has proved very useful in a small sample size: in one subgroup, we implemented some advanced policies that automatically triage Service Desk tickets by applying labels based on metadata and flagging tickets that appear to be duplicates of older items.

## Automated GitLab Settings

The `triage-ops` project has been [incrementally developed](./incremental-development) since mid-July and has become a pretty mature project. A newer, much simpler (for now) project that I've been working on is an automatic GitLab project/group configurator.

I don't know about you, but for me configuring GitLab settings can get very tedious very fast. You have 6 projects in a subgroup for a customer, and you realize an approval rule needs changed. You can either change it only in the affected project, or, knowing the new rule would be better practice for the whole group, you could go into each product's MR settings and create the new rule 6 times. What do you do? Do you let things get out of sync, or do you buckle down like a good maintainer and keep all projects updated?

I have always been the type to do the latter; however, ever since I was first put in charge of a project, I have had no choice but to do it manually.

Then, a couple months back, I found the [`gitlabform`](https://gitlabform.github.io/gitlabform/) tool. I've been itching to try it out, and recently I had some extra time to implement it in our namespace.

---

[`gitlabform`](https://gitlabform.github.io/gitlabform/) is a **configuration-as-code** tool that allows you to define GitLab settings for projects and groups and then apply then programmatically. Essentially, it takes YAML-defined settings and turns them into batches of GitLab API requests. You can do as much or as little as you want; the `gitlabform` docs say you can configure things from [basic project settings](https://gitlabform.github.io/gitlabform/reference/settings/#project-settings) all the way to [managing project members](https://gitlabform.github.io/gitlabform/reference/members/), [pipeline schedules](https://gitlabform.github.io/gitlabform/reference/pipeline_schedules/), and [webhooks](https://gitlabform.github.io/gitlabform/reference/webhooks/). It also supports configuring [overrides](https://gitlabform.github.io/gitlabform/reference/#configuration-hierarchy) for batches of subgroups and projects.

For our pilot, I kept things simple and just configured a bunch of settings that I commonly apply to every new project I create: [fast-forward merge](https://docs.gitlab.com/user/project/merge_requests/methods/#fast-forward-merge) with [automatic rebase](https://docs.gitlab.com/user/project/merge_requests/methods/#automatic-rebase-before-merge), [push rules](https://docs.gitlab.com/user/project/repository/push_rules/#verify-users) to restrict committer emails, [squash-merges](https://docs.gitlab.com/user/project/merge_requests/squash_and_merge/#configure-squash-options-for-a-project), [branch protections](https://docs.gitlab.com/user/project/repository/branches/protected/#protect-a-branch), and so on. I also took the opportunity to configure some things I previously hadn't bothered doing on lots of projects, like [squash-commit message templates](https://docs.gitlab.com/user/project/merge_requests/commit_templates/#supported-variables-in-commit-templates) and [MR title regexes](https://docs.gitlab.com/user/project/merge_requests/title_validation/).

I then set up a simple `preview`-`deploy` CI pipeline to run the prebuilt `gitlabform` Docker image with our settings, created an access token, and just like that, all of our rules were deployed to the hundreds of projects across our GitLab organization!

I think this will be a very powerful tool for enforcing organization-wide standards without a lot of administrative overhead. Changing the standard is as easy as updating the YAML config file and running a new pipeline.

## Conclusion

I've known about `gitlab-triage` for a long time, and `gitlabform` for a little while, but I had been reluctant to try and implement anything with them because (at the time) writing code was more expensive than it is now. I'm not a Ruby developer, so doing anything worthwhile with `gitlab-triage` would've been difficult, even with my skill at setting up GitLab CI pipelines.

However, with AI, the barrier to entry for implementing these tools was much lower. It only took a couple of days to get a basic implementation of the `gitlab-triage` engine running, and the `gitlabform` pipeline just a couple of hours; and I can confidently say that the time-savings from both projects have already led to a great ROI.

AI is not here to do the heavy lifting of designing and developing projects while you putter around labeling issues. It took me awhile to realize and act on that perspective, but I think it's important to keep in mind. Let AI set up the automations you wished you had three years ago so that you can focus on the work that really needs your attention!

These two tools have been very helpful, and I'm looking forward to whatever I find next to streamline our SDLC here at MRX!
