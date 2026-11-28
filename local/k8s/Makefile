PROFILE ?= observability
NS      := observability

.PHONY: cluster up stop clean status ui test logs render

cluster: ## Create the minikube cluster
	minikube start -p $(PROFILE) --driver=docker --cpus=4 --memory=8192 --disk-size=40g
	minikube addons enable metrics-server -p $(PROFILE)

up: ## Deploy (or update) the whole stack
	kubectl apply -k .
	kubectl -n $(NS) rollout status deploy --timeout=5m
	kubectl -n $(NS) rollout status ds/otel-collector --timeout=2m

status: ## Pods, PVCs and resource usage
	kubectl -n $(NS) get pods,pvc
	-kubectl -n $(NS) top pods

ui: ## Port-forward Grafana, MinIO console and OTLP to localhost
	@echo "Grafana        http://localhost:3000"
	@echo "MinIO console  http://localhost:9001  (minio / minio-local-password)"
	@echo "OTLP           localhost:4317 (gRPC), localhost:4318 (HTTP)"
	kubectl -n $(NS) port-forward svc/grafana 3000:3000 & \
	kubectl -n $(NS) port-forward svc/minio 9001:9001 & \
	kubectl -n $(NS) port-forward svc/otel-collector 4317:4317 4318:4318 & \
	wait

test: ## Send sample traces/logs/metrics via telemetrygen
	-kubectl -n $(NS) delete job telemetrygen --ignore-not-found
	kubectl apply -f test/telemetrygen.yaml
	kubectl -n $(NS) wait --for=condition=complete job/telemetrygen --timeout=3m

logs: ## Tail the collector
	kubectl -n $(NS) logs ds/otel-collector -f

render: ## Print the rendered manifests
	kubectl kustomize .

stop: ## Pause the cluster, keep all data
	minikube stop -p $(PROFILE)

clean: ## Delete the stack AND all stored data (namespace + PVCs)
	kubectl delete -k . --ignore-not-found
