# rh-advance-cluster-security

[Documentation Index](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9)

## The RHACS Architecture

![RHACS Architecture](./doc/image.png)

You install Central services on a single cluster. These services include the following components:

- **Central**: Central is the RHACS application management interface and services. It handles API interactions and user interface (RHACS Portal) access. You can use the same Central instance to secure multiple OpenShift Container Platform or Kubernetes clusters.
- **Central DB**: Central DB is the database for RHACS and handles all data persistence. It is currently based on PostgreSQL 13.
- **Scanner V4**: Beginning with version 4.4, RHACS contains the Scanner V4 vulnerability scanner for scanning container images. Scanner V4 is built on Claircore, which also powers the Clair scanner. Scanner V4 supports language and OS-specific image components, node, and platform scanning. Scanner V4 contains the **Indexer**, **Matcher**, and **DB** components.
    - **Scanner V4 Indexer**: The Scanner V4 Indexer performs image indexing, previously known as image analysis. Given an image and registry credentials, the Indexer pulls the image from the registry, finds the base operating system, if it exists, and looks for packages. The Indexer then stores and outputs an index report, which contains the findings for the given image.
    - **Scanner V4 Matcher**: The Scanner V4 Matcher performs vulnerability matching. If the Indexer that is installed in Central indexed the image, then the Matcher fetches the index report from the Indexer and matches the report with the vulnerabilities stored in the Scanner V4 database. If the Indexer that is installed in a Secured Cluster performed the indexing, then the Matcher uses the index report that was sent from that Indexer, and then matches against vulnerabilities. The Matcher also fetches vulnerability data and updates the Scanner V4 database with the latest vulnerability data. The Scanner V4 Matcher outputs a vulnerability report, which contains the final results of an image.
    - **Scanner V4 DB**: This database stores information for Scanner V4, including all vulnerability data and index reports. A persistent volume claim (PVC) is required for Scanner V4 DB on the cluster where Central is installed.
- **StackRox Scanner** (Deprecated): The StackRox Scanner originates from a fork of the Clair v2 open source scanner and was the default scanner for RHACS before Scanner V4.
    - **Scanner-DB** (Deprecated): This database contains data for the StackRox Scanner.

The RHACS scanner analyzes each image layer to determine the base operating system and identify programming language packages and packages that were installed by the operating system package manager. It matches the findings against known vulnerabilities from various vulnerability sources. In addition, it identifies vulnerabilities in the node’s operating system and platform.

[Full documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/architecture/acs-architecture#acs-central-services_acs-architecture)

[Scanner V4 vulnerability sources](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/architecture/acs-architecture#scanner-v4-vuln-sources)

You install the secured cluster services on each cluster that you want to secure by using the Red Hat Advanced Cluster Security. Secured cluster services include the following components:

- **Sensor**: Sensor is the service responsible for analyzing and monitoring the cluster. Sensor listens to the OpenShift Container Platform or Kubernetes API and Collector events to report the current state of the cluster. Sensor also triggers deploy-time and runtime violations based on RHACS policies. In addition, Sensor is responsible for all cluster interactions, such as applying network policies, initiating reprocessing of RHACS policies, and interacting with the Admission controller.
- **Admission controller**: The Admission controller prevents users from creating workloads that violate security policies in RHACS.
- **Collector**: Collector analyzes and monitors container activity on cluster nodes. It collects container runtime and network activity information and sends the collected data to Sensor.
- **Scanner V4**: Scanner V4 retrieves and scans images and indexes them. It is the default scanner for RHACS and contains the following components:
    - **Scanner V4 Indexer**: The Scanner V4 Indexer performs image indexing, previously known as image analysis. Given an image and registry credentials, the Indexer pulls the image from the registry. The Indexer finds the base operating system, if one exists, and looks for packages. It stores and outputs an index report, which contains the findings for the given image.
    - **Scanner V4 DB**: This database stores information for Scanner V4, including index reports. For best performance, configure a persistent volume claim (PVC) for Scanner V4 DB.
- **StackRox Scanner** (Deprecated): In Kubernetes, the secured cluster services include Scanner-slim as an optional component. However, on OpenShift Container Platform, RHACS installs a Scanner-slim version on each secured cluster to scan images in the OpenShift Container Platform integrated registry and optionally other registries.
    - **Scanner-DB** (Deprecated): This database contains data for the StackRox Scanner.

When secured cluster services are installed on the same cluster as Central services and installed in the same namespace, secured cluster services do not deploy Scanner V4 or StackRox Scanner components. Instead, it is assumed that Central services already include a deployment of Scanner V4 or StackRox Scanner.

[Full documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/architecture/acs-architecture#acs-secured-cluster-services_acs-architecture)

[External components](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/architecture/acs-architecture#external-components_acs-architecture)

[Interaction between components](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/architecture/acs-architecture#acs-architecture-interaction-between-services_acs-architecture)

## Examining image for vulnerabilities

RHACS scanners analyze each image layer to find packages and match them against known vulnerabilities by comparing them with a vulnerability database populated from different sources. These sources include Red Hat Vulnerability Exchange (VEX), the National Vulnerability Database (NVD), the Open Source Vulnerabilities (OSV) database, and operating system vulnerability feeds.

RHACS contains two scanners: Scanner V4 and the StackRox Scanner.

Scanner V4, built on Claircore, is the default scanner as of release 4.8. 

The StackRox Scanner, which originates from a fork of the Clair v2 open source scanner, is deprecated.

When the RHACS scanner finds any vulnerabilities, it performs the following actions:
- Shows them in the Vulnerability Management view for detailed analysis
- Ranks vulnerabilities according to risk and highlights them in the RHACS portal for risk assessment
- Checks them against enabled security policies

In detail, it performs the following actions:
- Central requests the Scanner V4 Indexer to download and index (analyze) given images.
- Scanner V4 Indexer pulls image metadata from registries to determine the layers of the image, and downloads each previously unindexed layer.
- Scanner V4 Indexer requests mapping files from Central that assist the indexing process. Scanner V4 Indexer produces in an index report.
- Central requests that Scanner V4 Matcher match given images to known vulnerabilities. This process results in the final scan result: a vulnerability report. Scanner V4 Matcher requests the latest vulnerabilities from Central.
- Scanner V4 Matcher requests the results of the image indexing, the index report, from Scanner V4 Indexer. It then uses the report to determine relevant vulnerabilities. This interaction occurs only when the image is indexed in the Central cluster. This interaction does not occur when Scanner V4 is matching vulnerabilities for images indexed in secured clusters.
- The Indexer stores data in the Scanner V4 DB that is related to the indexing results to ensure that image layers are only downloaded and indexed once. This prevents unnecessary network traffic and other resource utilization.
- When secured cluster scanning is enabled, Sensor requests Scanner V4 to index images. Scanner V4 Indexer requests mapping files from Sensor that assist the indexing process unless Central exists in the same namespace. In that case, Central is contacted instead.

Red Hat Advanced Cluster Security for Kubernetes periodically (every 4 hours) scans all active images and updates the image scan results to reflect the latest vulnerability definitions. Active images are the images you have deployed in your environment.

You can also use the roxctl CLI to check the image scan results on demand.

You can also configure RHACS to scan inactive (not deployed) images automatically. See this [doc](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/operating/examine-images-for-vulnerabilities#scan-inactive-images_examine-images-for-vulnerabilities).

[About vulnerabilities](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/operating/examine-images-for-vulnerabilities#about-vulnerabilities_examine-images-for-vulnerabilities)

## Verify image signature
See this [doc](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/operating/verify-image-signatures).

## Integrating with CI/CD systems
Before you deploy images, you can use RHACS to apply build-time and deploy-time security rules to your images.

The integration with your CI product functions by contacting your RHACS installation to check whether the image complies with build-time policies you have configured. If there are policy violations, a detailed message is displayed on the console log, including the policy description, rationale, and remediation instructions.

If possible, configure the version control system to block pull or merge requests from being merged if the build stage, which includes RHACS checks, fails.

Procedure;
1. Configure policies that apply to the build stage of the container lifecycle.
    - In the RHACS portal, go to Platform Configuration > Policy Management. 
    - Use global search to search for Lifecycle Stage:Build.
2. Integrate with the registry that images are pushed to during the build.
    - In the RHACS portal, go to Platform Configuration > Integrations.
    - Under the Image Integration section, look for highlighted Registry tiles.
    - Add the needed image registry if it misses.
3. Configure access
    - Create an API Token to authenticate against the Red Hat Advanced Cluster Security API Server.
4. Integrate with your CI pipeline
    - RHACS provides the roxctl command-line interface (CLI) to make it easy to integrate RHACS policies into your build pipeline.

Consider:
- CENTRAL_HOST is the DNS name or IP address of Central
- ROX_API_TOKEN is the API token to access Red Hat Advanced Cluster Security for Kubernetes.

[Using roxctl cli from a container](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/integrating/integrate-with-ci-systems#run-roxctl-from-container_integrate-with-ci-systems)

or download it directly from the RHACS Central using:
~~~shell
curl -H "Authorization: Bearer $ROX_API_TOKEN" https://$CENTRAL_HOST:443/api/cli/download/roxctl-linux -o roxctl && chmod +x ./roxctl
~~~

execute the image check command to scan the image for policy deviations and vulnerabilities:
~~~shell
export ROX_API_TOKEN=<api_token>
./roxctl image check --endpoint "$CENTRAL_HOST:443" --image "<your_registry/repo/image_name>"
~~~

After the build phase, the RHACS can apply deploy-time security rules.

In this case configure policies that apply to the deploy stage of the container lifecycle.

Red Hat Advanced Cluster Security for Kubernetes supports two forms of security policy enforcement for deploy-time policies: 
- hard enforcement through the admission controller;
- soft enforcement by RHACS Sensor;

The admission controller blocks creation or updating of deployments that violate policy. If the admission controller is disabled or unavailable, Sensor can perform enforcement by scaling down replicas for deployments that violate policy to 0.

If you want to check them earlier than deploy, you can use roxctl to check the image and its deployment file (in a CD pipeline for example)
~~~shell
export ROX_API_TOKEN=<api_token>
./roxctl image check --endpoint "$CENTRAL_HOST:443" --image "<your_deployment_file>"
~~~

## Integration with image registries

When you integrate with image registries, you can view important image details, such as image creation date and Dockerfile details (including image layers).

When you integrate with an image registry, RHACS does not scan all images in your registry. RHACS only scans the images when you:
- Use the images in deployments
- Use the roxctl CLI to check images
- Use a continuous integration (CI) system to enforce security policies

Usually the RHACS uses an automatic configuration to register itself with the image registry used by the workloads discovering image pull secrets.
In some cases we have to configure manually the image registry in the Platform Configuration > Integrations section.