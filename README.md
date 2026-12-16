# File Sharing App

This repository provides a generic file sharing application that integrates with the
[Siglet](https://github.com/eclipse-dataplane-core/dsdk-facet-rs/blob/main/docs/siglet.md) to act as a data plane
within a dataspace. The application allows users to manage their own files with metadata, which are stored in MongoDB,
and can transfer those files as part of transfers orchestrated via a control plane.

Therefore, the application exposes two APIs:
- `File API`: for managing files and their metadata, including upload, download, and deletion
- `File Sharing API`: for transferring files as part of a control-plane-orchestrated transfer

The application is designed in a generic way and serves as a reference for use-case specific applications.

# Prerequisites

- Java 25
- Docker
- kubectl
- Helm 3 or later

# Build & Run

The application is designed to run within a Kubernetes cluster and in combination with both a Keycloak and a Siglet
instance. While the application itself can generally also be run locally, this requires at least a Keycloak instance
to be able to the use the file API locally. Therefore, the following instructions focus on building and running the
application in a Kubernetes cluster.

## Build Docker Image

To build the Docker image for the application, run the following command:

```shell
docker build -t file-sharing-app:local .
```

## Deployment

The Helm chart in [`k8s/`](k8s/) deploys the application and a single MongoDB instance with a persistent volume.
Its defaults target [JAD](https://github.com/eclipse-dataspace-hub/jad): the `edc-v` namespace, a Gateway API
installation with an `edcv-gateway` Gateway, and running Keycloak and Siglet instances.

```shell
helm upgrade --install file-sharing-app ./k8s --namespace edc-v --create-namespace
```

To install a published chart, replace `./k8s` with `oci://ghcr.io/eclipse-dataspace-hub/charts/file-sharing-app` and pass
`--version <chart-version>`. The publishing workflow uses the Git tag (without a leading `v`) as the chart version;
manual runs use the version in `k8s/Chart.yaml`.

The chart uses the GHCR application image with the `latest` tag by default. Pin a published commit SHA with
`image.tag` for repeatable deployments. If you built `file-sharing-app:local`, load it into your cluster and add
`--set image.repository=file-sharing-app --set image.tag=local --set image.pullPolicy=IfNotPresent` to the Helm command.
Use `imagePullSecrets` for a private image.

After installation, the default route is `http://file-sharing-app.localhost`. Use a values override file (`-f`) to
change `config` (the Spring application settings) or `httpRoute`; set `httpRoute.enabled=false` for clusters without
Gateway API. See [`k8s/values.yaml`](k8s/values.yaml) for all settings.

The default MongoDB credentials are for local development only. Set `mongodb.existingSecret` to a Secret in the
release namespace with `username` and `password` keys for other deployments. MongoDB applies these credentials only
when initializing an empty volume, so use the existing database credentials when reusing a volume.

**Migrating from Kustomize:** Helm does not automatically adopt existing resources. Back up MongoDB before migration.
Stop the old MongoDB deployment before installing with `--set mongodb.persistence.existingClaim=mongodb-data` to
reuse its PVC. Remove or rename conflicting app resources and routes before installing. Uninstalling the chart removes
a chart-created PVC, but not a PVC supplied via `existingClaim`.

## Debugging

Add `--set debug.enabled=true` to the Helm command to enable JDWP, then forward the port to your local machine:

```shell
kubectl -n edc-v port-forward deployment/file-sharing-app 5005:5005
```

# Usage

As the file sharing API is intended for control-plane-orchestrated transfers, as a user, you will only interact with
file API, which is described in the following.

## API

The file API is rooted at `/api/files/{participantContextId}` and provides the following endpoints:

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/files/{participantContextId}` | Upload a multipart field named `file`; optionally include a `metadata` form field containing JSON. Returns the stored file metadata, including its `id`. |
| `GET` | `/api/files/{participantContextId}` | List metadata for files owned by this participant context. |
| `GET` | `/api/files/{participantContextId}/{id}/metadata` | Get metadata for a file. |
| `GET` | `/api/files/{participantContextId}/{id}` | Download a file. Add `?disposition=inline` to request inline display instead of attachment download. |
| `DELETE` | `/api/files/{participantContextId}/{id}` | Delete the file and its metadata. |

When uploading a file via the API, the complete file metadata will be returned, including the generated `id` of the
stored file. Use this ID on all endpoints that require a file ID.

> Note, that files and metadata are scoped to a specific participant context; any other participant context will not
> be able to access the files. The participant context ID for a request is obtained from both the request path and the
> Keycloak access token. If the two values do not match, the request will be rejected.

## Authorization

The file API is protected by Keycloak and expects a valid token for every request. You must therefore provide one,
containing the participant context ID claim as configured in `application.yml`, in the `Authorization` header of your
requests.

Example request for uploading a file with metadata:

```shell
curl -X POST "http://file-sharing-app.localhost/api/files/participant-123" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./example.txt" \
  -F 'metadata={"category":"example"}'
```
