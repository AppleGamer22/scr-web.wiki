## Persistent Volumes
### Database
```yml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: database-persistent-volume
  labels:
    type: local
spec:
  storageClassName: generic
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/db
```
#### scr-web
```yml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: scr-web-persistent-volume
  labels:
    type: local
spec:
  storageClassName: generic
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /scr/users
```