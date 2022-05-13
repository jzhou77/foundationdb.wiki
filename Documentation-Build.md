
1. `ninja docpreview` starts a web server at a local port: e.g., `Serving HTTP on 0.0.0.0 port 14244 (http://0.0.0.0:14244/)`
2. Since this web server is in `okteto`, need to do port fowarding:

```
$ ssh -L 14244:localhost:14244 jzhou-dev.okteto
```
Or
```
  $ kubectl get all
  $ kubectl port-forward replicaset.apps/jzhou-dev-6df7457774 14244 14244
 ```

3. Navigate to `http://localhost:14244/performance.html`.