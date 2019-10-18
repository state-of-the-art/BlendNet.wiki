You can use BlendNet without addon, but that will require some additional skills
and a general understanding of some basic BlendNet concepts.

NOTE: BlendNet is still in development and it's not the main usecase - so expect to
see errors or some not completed functionality.

You don't need to use the BlendNet addon to actually run the task, you always can
start the Manager manually (with providing some configuration) and feed it with
your project and it's dependencies using curl or any other method to interact with
REST api.

BlendNet using a simple REST API to establish communication between the components,
so if you know credentials - you can always send your blend file to the manager:
```
$ for f in blendcache_*/*000323* tex/* test-project.blend; do
    curl -u user:password --insecure \
      --header "X-Checksum-Sha1:$(shasum -a 1 "${f}" | cut -d ' ' -f 1)" \
      --upload-file "${f}" "https://localhost:8443/api/v1/task/test2/file/${f}"
  done
$ curl -u user:password --insecure -X PUT \
    -d '{"samples": 1000, "project": "test-project.blend", "frame": 323}' \
    "https://localhost:8443/api/v1/task/test2/config"
$ curl -u user:password --insecure "https://localhost:8443/api/v1/task/test2/run"
```

NOTE: It's mandatory to use only relative paths - so make sure all your deps are in
the same working directory as the main project blend file.