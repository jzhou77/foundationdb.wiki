```
git clone https://github.com/FoundationDB/fdb-joshua.git
cd fdb-joshua

docker build .
docker images
docker tag 854c4d8bc453 fdb-joshua:latest

docker run -it -v /root:/jzhou -u root:root fdb-joshua bash
```