## Persistent Volume Claims
```yml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-persistent-volume-claim
spec:
  storageClassName: generic
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: scr-web-persistent-volume-claim
spec:
  storageClassName: generic
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```
## Deployment
```yml
apiVersion: v1
kind: Deployment
metadata:
  labels:
    app: scr-web
  name: scr-web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: scr-web-pod
  template:
    metadata:
      labels:
        app: scr-web-pod
    spec:
      containers:
      - name: scr-web
        image: applegamer22/scr-web:<version>
        env:
        - name: JWT_SECRET
          value: <some_private_key>
        ports:
        - containerPort: 4100
      - name: database
        volumeMounts:
          - mountPath: /data/db
            name: database-data
        image: mongo:<version>
        ports:
        - containerPort: 27017
      volumes:
      - name: scr-web-data
        persistentVolumeClaim:
          claimName: scr-web-persistent-volume-claim
      - name: database-data
        persistentVolumeClaim:
          claimName: database-persistent-volume-claim
      restartPolicy: Always
```
## Service
```yml
apiVersion: v1
kind: Service
metadata:
  name: database-service
spec:
  ports:
  - name: "27017"
    port: 27017
    targetPort: 27017
  - name: "4100"
    port: 4100
    targetPort: 4100
```