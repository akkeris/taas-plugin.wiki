With set-up done, we&#39;re ready to register tests.  Tests are registered

- per Akkeris app
`fooapp-space-qa` and `fooapp-space-stg` are two different apps

PREP:

- It&#39;s helpful to have the app details on hand before you begin
`$ aka apps:info –a fooapp-space-qa`
- If code will be promoted from once app/space to another, a pipeline needs to be set up.  Look for the name of the pipeline in the output for the above command.  If there isn&#39;t one there and you need one, see [pipelines](https://docs.octanner.io/Overview/07.-Pipelines/) and [pipelines cheatsheet](https://docs.octanner.io/Overview/22.-Cheat-Sheet/#creating-a-pipeline).

- Akkeris must be installed on your machine.
How to: [https://docs.octanner.io/Overview/01.-Installing-and-Getting-Started/](https://docs.octanner.io/Overview/01.-Installing-and-Getting-Started/)

- If you have Akkeris installed already, update it
`$ aka update`

- Install Akkeris taas plugin on our machine
`$ aka plugins:install taas`

- Use Akkeris taas plugin to register tests
`$ aka taas:tests:register`

       - Fill in the requested fields:
```
App Name = <app_name>  (e.g. metis-space-qa)

Job Name = <appName>  (e.g. metis-space-qa)

Job Space = taas

Image = quay.octanner.io/developer/<docker_repo_name>:latest  (e.g. quay.octanner.io/developer/metis:latest)

Pipeline Name = <pipelineName>  (e.g. fooapp-pipe) OR manual  (if you do not want code automatically promoting to next env upon successful test run.)

Transition from = <stage_promoting_from:appName_promoting_from>  (e.g. development:metis-space-qa) OR manual if code-promote is manual)

Transition to = <stage_promoting_to:appName_promoting_to>   (e.g. staging:metis-space-stg) OR  manual  (if code-promote is manual)

Timeout = <how long before tests timeout in seconds>   (e.g.  180)

Start delay = <how many seconds before running tests> (e.g.  120)  (gauge based on how long app takes to load)

Slack Channel (no leading #) = the slack channel to which the test run results will be posted.

Environment variables = <enter/return> It's easier to skip this step and do it as a separate command.
```

!!! note
    Akkeris pipelines do not have a concept of a “qa” space.

 
    Spaces are either ‘development’, ‘staging’, or ‘production’.   In a typical pipeline, apps in ‘development’ space promote to ‘staging’ and apps in a ‘staging’ space promote to ‘production’, but other configurations are possible.


- Verify your test was registered
`$ aka taas:tests`
    - Look for the test you just set up
- Set your environment variables
`$ aka taas:config:set <name_of_test or test_id> KEY=value`

      - eg. `$ aka taas:config:set metis-space-tests-taas APP_ENV=development`
      - eg. `$ aka taas:config:set metis-space-tests-taas APP_PATH=metis-api`

    - The above config points the tests at the &#39;development&#39; space (typically the app&#39;s first env, frequently referred to as &#39;qa&#39; or &#39;dev&#39;).  It will also run tests located in the &#39;spec/features/metis-api&#39; directory.

- Add your secrets
`aka taas:secret:create <name_of_test or test_id> -p <plan_name:qa>`

      - eg. `$ aka taas:secret:create metis-space-taas metis-tokens:qa`
      - eg. `$ aka taas:secret:create metis-space-taas mailinator-tokens:qa`

- Review your test registration details for accuracy
 `$ aka taas:tests:info`
  - If you need to redo something, here are some helpful commands:
  - `$ aka taas:tests:update -h`
  - `$ aka taas:config:unset -h`
  - `$ aka` (Scroll to bottom of list to see all taas commands. Type –h next to any to see options/for help.)

- Repeat test registration steps for each additional environment/space/app.

- Trigger tests to run in the first environment

`$ aka taas:tests:trigger <name_of_test or test_id>`
      `(e.g. $ aka taas:tests:trigger metis-space-qa-tests-taas)`

- check logs... check logs ... check logs
  - Check Slack channel for status
    -  &#39;Logs&#39; link for raw log data straight from Akkeris
    - &#39;Kibana&#39; link for pretty and searchable log data
      - JSON tab for prettier view of test specifics
      - Landing tab for better view of meta info
    - &#39;Rerun&#39; link to rerun tests
    - &#39;Commit&#39; link to last commit on github prior to merge

      - If auto-promote is enabled for the env for which you reran tests, code will auto-promote to next env if tests pass and the tests will run for that next env if it has tests registered for it.  Results will be output to the slack channel.

REGISTER TESTS FROM MULTIPLE SUITES TO ONE APP:

    - You can register tests from more than one test suite to an Akkeris app. 
 
      - If you're using `auto-promote` from one space to another, you'll have to choose which test registration triggers that promote.  Only one test run can result in `auto-promote`.  The remaining must be set to `manual`.

ROCK ON!


