# What is Helm?

* Helm is Kubernetes package manager. It enables applications and services to be packaged together, configured and deployed onto Kubernetes clusters.

* Helm is like the package managers in other operating systems and programming languages, like `apt` or `RubyGems`.

# Who manages it?

* Helm is part of the CNCF and an official Kubernetes project.

# What does it do?

Helm can:
* install and upgrade software and dependences
* retrieve software packages from repositories
* configure deployments

# How does Helm do this?

* `helm` - a command line tool that interfaces with Helm
* `tiller` - a server component that runs on Kubernetes clusters
  * `tiller` takes `helm` commands and manages software configuration and deployment on the cluster 
* Helm charts - the format that Helm uses for packaging
  * `https://github.com/helm/charts` is an official chart repo

# Helm Charts

* Helm charts consist of YAML configuration files and templates. They are rendered into Kubernetes manifests.
* Chart directories:
  * `charts/` - chart dependencies that are managed manually
  * `templates` - template files that, along with configuration values from `values/yaml`, can be rendered into Kubernetes manifest files.
  * `Chart.yaml` - contains chart metadata like the chart name and version
  * `LICENSE` - the chart license
  * `README.md` a readme file
  * `requirements.yaml` - a file that lists dependencies for the chart
  * `values.yaml` - configuration values

## Where can helm charts be installed from?

* a local directory
* from a `.tar.gz` package
* from chart repos

# Chart Repositories

* **stable** - the default Helm chart repository, pointing to a Google Storage bucket
* an official incubator repo
* Bitnami Helm Charts

## Configuring Charts

* the `values.yaml` file has default configuration values, these can be customized
* values are used for things configuring Kubernetes primitives or actual applications

## Releases

* a **release** is the combination of the templates and configuration values, which are rendered into manifests and deployed by the Kube API
* releases enable multiple instances of an application running on Kubernetes to be configured and updated in different ways
* a **revision** is an upgrade of a release, and releases can be rolled back to earlier versions
