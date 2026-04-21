Hello World Argo CD Provider
============================

This repo is the provider-side GitOps input for the KubePlus Hello World
Argo CD example.

What this repo manages
----------------------

- The provider-side `ResourceComposition` for `HelloWorldService`
- The Argo CD `Application` that syncs that provider manifest

What this repo does not manage
------------------------------

- KubePlus installation
- Argo CD installation
- Consumer-side tenant instances of `HelloWorldService`

Quick start
-----------

1. Make sure Argo CD sync impersonation is enabled and the `kubeplus-provider`
   AppProject exists.

2. Apply the provider app:

   `kubectl apply -f argocd-provider-app.yaml -n argocd`

3. Wait for the CRD:

   `until kubectl get crds | grep helloworldservices.platformapi.kubeplus; do echo "Waiting for CRD..."; sleep 1; done`

4. Verify:

   `kubectl get application kubeplus-hello-world-provider -n argocd`
   `kubectl get resourcecomposition -A | grep hello-world-service-composition`
   `kubectl get crds | grep helloworldservices.platformapi.kubeplus`
