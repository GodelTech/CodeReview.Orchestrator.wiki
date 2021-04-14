## Docker Engine Manifest

When workflow is executed Docker Engine information can be provided optionally. This manifest looks as follows:

``` yaml

defaultEngine: default
engines:
  default:
    os: Linux
    url: http://ip172-18-0-70-c1m20ije75e000av0v8g-2375.direct.labs.play-with-docker.com/
    workerImage: alpine
  remote:
    os: Linux
    url: http://ip172-18-0-70-c1m20ije75e000av0v8g-2375.direct.labs.play-with-docker.com/
    workerImage: alpine
    features:
    - feature1

```
