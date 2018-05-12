To contribute evaluation results, you need to upload the measured metrics in YAML format, as well as new testbed, protocol and setup descriptions if required.
You will need to get familiar with:
* The repository structure: [doc:code-structure]
* The data format for experimental results can be found at [doc:data-schema-xp]

Concretely, you need to add:
* one `.yml` file for each run;
* a `.md` file for the new setup;
* a `.md` file for any new testbed and protocol.

Check out [example results already in the repo](https://github.com/iot-benchmark/iot-benchmark.github.io/tree/master/_data/results).

The way to contribute the data to the repo is via [Github pull requests](https://help.github.com/articles/creating-a-pull-request/).
Note that you do not have to create the PR manually with git.
You can just as well use the Github Web interface to draft a file and submit a PR directly.

[doc:code-structure]: https://github.com/iot-benchmark/iot-benchmark.github.io/wiki/Code-Structure
[doc:data-schema-xp]: https://github.com/iot-benchmark/iot-benchmark.github.io/wiki/Data-Schema#experimental-results