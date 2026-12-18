# Docker images for Control Center

This repo provides build files for [Control Center](https://www.confluent.io/confluent-control-center/) Docker images.

## Properties

Properties are inherited from a top-level POM. Properties may be overridden on the command line (`-Ddocker.registry=testing.example.com:8080/`), or in a subproject's POM.

- *docker.skip-build*: (Optional) Set to `false` to include Docker images as part of build. Default is 'false'.
- *docker.skip-test*: (Optional) Set to `false` to include Docker image integration tests as part of the build. Requires Python 2.7, `tox`. Default is 'true'.
- *docker.registry*: (Optional) Specify a registry other than `placeholder/`. Used as `DOCKER_REGISTRY` during `docker build` and testing. Trailing `/` is required. Defaults to `placeholder/`.
- *docker.tag*: (Optional) Tag for built images. Used as `DOCKER_TAG` during `docker build` and testing. Defaults to the value of `project.version`.
- *docker.upstream-registry*: (Optional) Registry to pull base images from. Trailing `/` is required. Used as `DOCKER_UPSTREAM_REGISTRY` during `docker build`. Defaults to the value of `docker.registry`.
- *docker.upstream-tag*: (Optional) Use the given tag when pulling base images. Used as `DOCKER_UPSTREAM_TAG` during `docker build`. Defaults to the value of `docker.tag`.
- *docker.test-registry*: (Optional) Registry to pull test dependency images from. Trailing `/` is required. Used as `DOCKER_TEST_REGISTRY` during testing. Defaults to the value of `docker.upstream-registry`.
- *docker.test-tag*: (Optional) Use the given tag when pulling test dependency images. Used as `DOCKER_TEST_TAG` during testing. Defaults to the value of `docker.upstream-tag`.
- *docker.os_type*: (Optional) Specify which operating system to use as the base image by using the Dockerfile with this extension. Valid values are `ubi8`. Default value is `ubi8`.
- *CONFLUENT_PACKAGES_REPO*: (Required) The Confluent Platform RPM repository the image installs packages from, in the form `https://packages.confluent.io/rpm/<major>.<minor>`. Example: `https://packages.confluent.io/rpm/7.9`
- *CONFLUENT_VERSION*: (Required) The full Confluent Platform release version to install. It must match the branch you build. Example: `7.9.11`


## Building

This project builds Docker images with Maven. The image installs Confluent Platform packages from `packages.confluent.io`, and Maven needs Confluent's public Maven repository for the parent POMs.

### 1. Check out a `-post` branch

Build from a release branch whose name ends in `-post`, for example `7.9.11-post`. These match released Confluent Platform versions whose packages are public.

**Do not** build from `master`, `8.x` or `7.x`. These are development branches, and their packages are not public, so the build fails.

```
git clone --branch 7.9.11-post https://github.com/confluentinc/control-center-images.git
cd control-center-images
```

### 2. Add Confluent's Maven repository to `~/.m2/settings.xml`

This repo's `pom.xml` inherits from `io.confluent:common-docker`, which is published only to `https://packages.confluent.io/maven/`. Add it to `~/.m2/settings.xml`:

```xml
<settings>
  <profiles>
    <profile>
      <id>confluent</id>
      <repositories>
        <repository>
          <id>confluent</id>
          <url>https://packages.confluent.io/maven/</url>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>confluent</id>
          <url>https://packages.confluent.io/maven/</url>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>confluent</activeProfile>
  </activeProfiles>
</settings>
```

### 3. Build the image

First, find which Maven profile builds the images on your branch. Newer releases build with `docker-fabric8`, older ones with `docker`:

```
mvn help:all-profiles -N | grep -q 'Profile Id: docker-fabric8' && echo docker-fabric8 || echo docker
```

Then build with that profile. Replace `7.9.11` and `7.9` with the version of the branch you checked out:

```
mvn clean package -P<profile> -DskipTests \
    -Ddocker.upstream-registry=docker.io/ \
    -Ddocker.upstream-tag=7.9.11 \
    -DCONFLUENT_PACKAGES_REPO='https://packages.confluent.io/rpm/7.9' \
    -DCONFLUENT_VERSION='7.9.11'
```

For example, on `7.9.11-post` the profile is `docker-fabric8`, so the command is `mvn clean package -Pdocker-fabric8 -DskipTests ...`.

If the profile is `docker` and you are on a Mac with Apple Silicon, this command fails. See [Apple Silicon and the `docker` profile](#apple-silicon-and-the-docker-profile) below.

If you set `DOCKER_HOST` (see [Docker Desktop on macOS](#docker-desktop-on-macos) below) and the profile is `docker-fabric8`, use `-P 'docker-fabric8,!docker'` instead. On this repo's branches, setting `DOCKER_HOST` also switches on the older `docker` profile, which fails on Apple Silicon.

To confirm the image was built, check that the `cp-enterprise-control-center` module takes minutes rather than seconds, and list it:

```
docker images | grep cp-enterprise-control-center
```

What each setting does:

- `CONFLUENT_PACKAGES_REPO` and `CONFLUENT_VERSION` tell the image build which Confluent Platform packages to install. Without them, the package install step inside `docker build` fails.
- `docker.upstream-registry=docker.io/` and `docker.upstream-tag` make the build pull its base image (for example `confluentinc/cp-base-new:7.9.11`) from Docker Hub. Without them, the build looks for the base image in the `placeholder/` registry, which does not exist. Keep the trailing `/`.

The built image is tagged `placeholder/confluentinc/cp-enterprise-control-center:<version>-ubi8`, for example `placeholder/confluentinc/cp-enterprise-control-center:7.9.11-ubi8`. Set `-Ddocker.registry=<your-registry>/` to use a different prefix.

### Docker Desktop on macOS

Maven's Docker plugins look for Docker at `/var/run/docker.sock`. Docker Desktop on macOS uses `~/.docker/run/docker.sock`, so set `DOCKER_HOST` before building:

```
export DOCKER_HOST=unix://$HOME/.docker/run/docker.sock
```

Without it, the build fails with `No <dockerHost> given, no DOCKER_HOST environment variable`.

### Apple Silicon and the `docker` profile

Older branches (for example `7.9.0-post`) build with the `docker` profile, which uses an older Maven plugin (`dockerfile-maven-plugin`) that does not run on Apple Silicon. The build fails with `UnsatisfiedLinkError` and `missing compatible architecture (have 'i386,x86_64', need 'arm64e, arm64e.v1, arm64, arm64')`.

On those branches, build the image with `docker build` instead. Maven is not needed, because the Dockerfile only copies files that are already in the repository. Replace `7.9.0` and `7.9` with the version of the branch you checked out:

```
cd control-center
docker build -f Dockerfile.ubi8 \
    --build-arg DOCKER_UPSTREAM_REGISTRY=docker.io/ \
    --build-arg DOCKER_UPSTREAM_TAG=7.9.0 \
    --build-arg CONFLUENT_PACKAGES_REPO=https://packages.confluent.io/rpm/7.9 \
    --build-arg CONFLUENT_VERSION=7.9.0 \
    --build-arg PROJECT_VERSION=7.9.0 \
    --build-arg ARTIFACT_ID=cp-enterprise-control-center \
    -t placeholder/confluentinc/cp-enterprise-control-center:7.9.0-ubi8 .
```

## License

Usage of this image is subject to the license terms of the software contained within. Please refer to Confluent's Docker images documentation [reference](https://docs.confluent.io/platform/current/installation/docker/image-reference.html) for further information. The software to extend and build the custom Docker images is available under the Apache 2.0 License.