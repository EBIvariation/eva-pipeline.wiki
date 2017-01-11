Job workflows are implemented using [the Spring Batch framework](http://projects.spring.io/spring-batch/), whose main advantages are:

* Automated tracking of job status
* Resuming capabilities: after a failed run, the next one will skip automatically all the successful steps in a job, and successful chunks in a step from that job
* Component-based job definition
  * A job is made of steps
  * A step can be self-contained (tasklet), or made of reader + processor + writer(s)
* Easy-to-replace components thanks to Spring's dependency injection

## Spring Batch API

Jobs must implement the [Job interface](http://docs.spring.io/spring-batch/apidocs/org/springframework/batch/core/Job.html).

Jobs can share sequences of steps known as "flows". These flows must implement the [Flow interface](http://docs.spring.io/spring-batch/apidocs/org/springframework/batch/core/job/flow/Flow.html).
