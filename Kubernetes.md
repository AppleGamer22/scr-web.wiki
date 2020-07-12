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
        volumeMounts:
        - mountPath: /scr/users
          name: scr-web-data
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
        hostPath:
          path: <directory>
      - name: database-data
        hostPath:
          path: <directory>
      restartPolicy: Always
```
## Service
```yml
apiVersion: v1
kind: Service
metadata:
  name: scr-web-service
spec:
  ports:
  - name: "27017"
    port: 27017
    targetPort: 27017
  - name: "4100"
    port: 4100
    targetPort: 4100
```