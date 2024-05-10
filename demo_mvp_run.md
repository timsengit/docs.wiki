

```
# The engine "node" is incompatible with this module. Expected version "8 || 10 || 12 || 14 || 16 || 17". Got "18.12.0"
# $ docker run -it --workdir /data -v $(pwd):/data -p 3000:3000 --rm --name logicflowdemo node:17.0.0 bash
# $ docker run -it --workdir /data -v $(pwd):/data -p 3000:3000 --rm --name logicflowdemo node:12.0.0 bash
# The engine "node" is incompatible with this module. Expected version "^10.13.0 || ^12.13.0 || ^14.15.0 || >=15.0.0". Got "12.0.0"

# $ docker run -it --workdir /data -v $(pwd):/data -p 3000:3000 --rm --name logicflowdemo node:12.13.0 bash
```