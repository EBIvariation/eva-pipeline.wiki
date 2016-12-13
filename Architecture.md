## Batch framework
Job workflows are implemented using [the Spring Batch framework](http://projects.spring.io/spring-batch/), whose main advantages are:

* Automated tracking of job status
* Resuming capabilities: after a failed run, the next one will skip automatically all the successful steps in a job, and successful chunks in a step from that job
* Component-based job definition
  * A job is made of steps
  * A step can be self-contained (tasklet), or made of reader + processor + writer(s)
* Easy-to-replace components thanks to Spring's dependency injection

## Database back-end

The database used to store the variation data is [MongoDB](https://www.mongodb.com/). This technology provides advantages such as automated sharding and the ability to handle flexible schemas, with good support for arrays, maps, etc.

Please find more information about the EVA database design in [Database Schema](https://github.com/EBIvariation/eva-pipeline/wiki/Database-schema).