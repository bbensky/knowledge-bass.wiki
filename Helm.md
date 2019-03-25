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
  * `Chart.yaml` - contains chart metadata, like the name and version
  * `LICENSE` - the chart license
  * `README.md` a readme file
  * `requirements.yaml` - a file that lists dependencies for the chart
  * `values.yaml` - configuration values


