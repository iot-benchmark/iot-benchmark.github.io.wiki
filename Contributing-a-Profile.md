To contribute a profile, all you need to do is add the relevant description in Markdown format to the Github repository.
You will need to get familiar with:
* The repository structure: [doc:code-structure]
* The data format for profiles, metrics and parameters can be found at [doc:data-schema-profiles]

Concretely, for a new profile, you need to add:
* a new `.md` file for the profile;
* if new input parameters, observed/output metrics are needed, a `.md` file for each.

For inspiration, check out [example profiles already in the repo](https://github.com/iot-benchmark/iot-benchmark.github.io/tree/master/_profiles).

The way to contribute the data to the repo is via [Github pull requests](https://help.github.com/articles/creating-a-pull-request/).
Note that you do not have to create the PR manually with git.
You can just as well use the Github Web interface to draft a file and submit a PR directly.

[doc:code-structure]: https://github.com/iot-benchmark/iot-benchmark.github.io/wiki/Code-Structure
[doc:data-schema-profiles]: https://github.com/iot-benchmark/iot-benchmark.github.io/wiki/Data-Schema#profiles