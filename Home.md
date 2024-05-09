Welcome to the docs wiki!


run demo organizer
```  
cd demo/organizer  
docker run -it  -v $(pwd):/data -p 3000:3000 --rm --name logicflowdemo node:18.12.0 bash  
yarn install  
yarn serve  

edit package.json
  "scripts": {
    "serve": "vue-cli-service serve --port 3000",
    "build": "vue-cli-service build"
  },

```