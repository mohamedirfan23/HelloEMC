# Jenkins Integration Demo

A minimal sample project for testing a Jenkins pipeline.

## Files

- `Jenkinsfile` — Jenkins declarative pipeline that prints the demo message.
- `hello.sh` — Standalone shell script that prints the same message.

## Run in Jenkins

1. Push this project to a Git repository.
2. In Jenkins, create a Pipeline job.
3. Configure it to use this repository and its `Jenkinsfile`.
4. Run **Build Now** and check the Console Output.

Expected output:

```text
Hello from Jenkins Integration demo!
```

## Run locally

```sh
sh hello.sh
```
