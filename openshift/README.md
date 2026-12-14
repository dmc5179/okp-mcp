# Deploying RHOKP plus MCP to OCP

https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/interacting_with_the_command-line_assistant/index#using-the-mcp-server-for-rhel-in-air-gapped-environments

1. Create namespace

If using another namespace the subsequent yaml files need to be updated

```console
oc new-project rhokp-server
```

2. Deploy RHOKP
```console
export RHOKP_KEY="key from RHN"
envsubst < 01-rhokp.yaml | oc create -f -
```

3. Deploy MCP Server
```console
oc create -f 02-rhokp-mcp-server.yaml
```

4. (Optional) Horizontal Pod Autoscaler for MCP Server
```console
oc create -f 03-rhokp-mcp-server-hpa.yaml
```

5. (Optional) Vertical Pod Autoscaler for RHOKP Server
```console
oc create -f 04-rhokp-vpa.yaml
```

6. (Optional) Pod Disruption Budget for RHOKP
```console
oc create -f 05-rhokp-pdb.yaml
```

7. (Optional) Point document links at your own RHOKP in disconnected clusters

The MCP server returns document links on `https://access.redhat.com`, which users
in a disconnected cluster cannot open. RHOKP serves the same documents at the
same paths, so the links work once their host points at your RHOKP web server.

The `link-rewrite` component adds an httpd sidecar to the MCP server pod that
does this rewrite. It takes over port 8000 and moves the MCP server to
`127.0.0.1:8001` inside the pod, so the Service, Route and the OpenShift
Lightspeed `OLSConfig` URL stay as they are. It also rewrites links back in
requests, so `get_document` still finds a document from a rewritten link.

First expose the RHOKP web UI (for example with a Route to the `rhokp-server`
Service on 8080 or 8443), then set `DOC_LINK_BASE` in
`kustomize/components/link-rewrite/configmap.yaml` to its scheme and host, for
example `https://docs.mydomain.com`. Mirror the httpd image named in
`kustomize/components/link-rewrite/deployment-patch.yaml`.

With the numbered manifests:
```console
oc apply -f kustomize/components/link-rewrite/configmap.yaml
oc -n rhokp-server patch deployment rhokp-mcp-server --type strategic \
  --patch-file kustomize/components/link-rewrite/deployment-patch.yaml
```

With kustomize or Argo CD, uncomment the `components:` block in
`kustomize/kustomization.yaml`.

To check it, run one search through the MCP server and confirm the `URL:` lines
start with your `DOC_LINK_BASE`, then pass one of those URLs to `get_document`.

This covers links from this MCP server only. Links from OpenShift Lightspeed's
own built-in RHOKP still point at the public site; RFE OLS-5046 asks for a
setting to change that.
