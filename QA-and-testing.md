new page, needs developing, for now just a bunch of notes

* HA dev docs [Development Checklist](https://developers.home-assistant.io/docs/en/development_checklist.html)
* Prerequisites for core integration PR
  * have a look at what came up with alex's [previous PR](https://github.com/home-assistant/home-assistant/pull/21144)
  * we need a documentation PR on the [main doc repo](https://github.com/home-assistant/home-assistant.io) too 
    * like alex's [previous doc PR](https://github.com/home-assistant/home-assistant.io/pull/9396) and [original doc PR](https://github.com/home-assistant/home-assistant.io/pull/8764)
* Some QA checklist items for code structure from the 'great migration' that broke the previous `warmup4ie`
  * https://developers.home-assistant.io/blog/2019/04/12/new-integration-structure.html
  * https://developers.home-assistant.io/blog/2019/02/19/the-great-migration.html
* 

[Tutorial on Python Testing](https://realpython.com/python-testing/) including a comparison of test runners.

CI test examples:

* `tox -e py37 -- tests/components/your_components`
* `pylint homeassistant`
* `pre-commit run flake8 --all-files` 
