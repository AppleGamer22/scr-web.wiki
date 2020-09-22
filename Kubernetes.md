## scr-web Deployment & Service
```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: scr-web
  name: scr-web-deployment
spec:
  selector:
    matchLabels:
      app: scr-web-pod
  replicas: 1
  template:
    metadata:
      labels:
        app: scr-web-pod
    spec:
      containers:
        - name: scr-web
          volumeMounts:
            - mountPath: /scr/users
              name: scr-web-data
          image: applegamer22/scr-web:<version>
          env:
            - name: JWT_SECRET
              value: <some_private_key>
            - name: DATABASE_URL
              value: mongodb://<database_service_name>:27017/<some_database>
          ports:
            - containerPort: 4100
      volumes:
        - name: scr-web-data
          hostPath:
            path: <some_local_directory>
      restartPolicy: Always
---
apiVersion: v1
kind: Service
metadata:
  name: scr-web-service
spec:
  type: NodePort
  selector:
    app: scr-web-pod
  ports:
  - port: 4100
    targetPort: 4100
    nodePort: 31000
    name: scr-web
```
* For [applegamer22/scr-web](https://hub.docker.com/r/applegamer22/scr-web):
  * A JWT_SECRET environment variable
  * A DATABASE_URL for the MongoDB URL of the `docker-compose` environment (`mongodb://database-service:27017/scr` for example mentioned above)
  * A host port routed to container port 4100
  * A host directory volumed to container directory `/scr/users`
## Database Deployment, Service & Storage
```yml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: database-volume
  labels:
    type: local
spec:
  storageClassName: standard
  accessModes:
    - ReadWriteMany
  hostPath:
    path: <some_local_directory>
  capacity:
    storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-volume-claim
spec:
  storageClassName: standard
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: database-pod
  name: database-deployment
spec:
  selector:
    matchLabels:
      app: database-pod
  replicas: 1
  template:
    metadata:
      labels:
        app: database-pod
    spec:
      containers:
        - name: database
          volumeMounts:
            - mountPath: /data/db
              name: database-data
          image: mongo:<version>
          ports:
            - containerPort: 27017
      volumes:
        - name: database-data
          hostPath:
            path: <database_directory>
      restartPolicy: Always
---
apiVersion: v1
kind: Service
metadata:
  name: database-service
spec:
  selector:
    app: database-pod
  ports:
  - port: 27017
    targetPort: 27017
    name: database
```
* For [MongoDB](https://hub.docker.com/_/mongo):
  * A host port routed to container port 27017
  * A host directory volumed to container directory `/data/db`