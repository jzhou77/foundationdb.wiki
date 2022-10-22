```
git clone https://github.com/FoundationDB/fdb-joshua.git
cd fdb-joshua

docker build .
docker images
docker tag 854c4d8bc453 fdb-joshua:latest

docker run -it -v /root:/jzhou -u root:root fdb-joshua bash
```

```
[root@jzhou-dev-okteto-74d945965d-d2xd4 ~]# docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
47ac4586a1e2        fdb-joshua          "bash"              13 seconds ago      Up 11 seconds                           wizardly_williams
[root@jzhou-dev-okteto-74d945965d-d2xd4 ~]# docker cp correctness-7.2.0.tar.gz 47ac4586a1e2:/tmp
```