```yml
  version: "3"
  services:
    scr:
      container_name: scr
      image: applegamer22/scr-web:<version>
      environment:
      JWT_SECRET: <some_private_key>
      ports:
        - 4100:4100
        - 4200:4200
        - 7777:7777
      volumes:
        - ./some_local_directory:/scr/users
    database:
      container_name: database
      image: mongo:4.2.0
      restart: always
      volumes:
        - ./database_directory:/data/db
      ports:
        - 27017:27017
```