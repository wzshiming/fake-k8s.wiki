1. Start fake cluster with prometheus
``` shell
./fake-k8s.sh create --prometheus-port 9090
```

2. Start Grafana
``` shell
docker run -d --name=grafana -p 3000:3000 docker.io/grafana/grafana:8.5.2
```

3. Open your web browser and go to http://localhost:3000

4. On the login page, enter `admin` for username and password

5. Add Prometheus Datasource `http://host.docker.internal:9090` on Grafana

6. Import via grafana.com code `16248` on Grafana
