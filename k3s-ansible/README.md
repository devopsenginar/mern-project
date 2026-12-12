## Install mise

```sh
curl https://mise.run | sh
```

## Set up Python and uv

```sh
mise use -g python@3.14.7
mise use uv@0.12.7
```

## Install Ansible dependencies

```sh
pip install --upgrade pip
uv pip install -r requirements.txt
uv run ansible-galaxy collection install -r requirements.yml -p ./.collections
```

## Verify Ansible connectivity

```sh
uv run ansible all -m ping -i inventory.yml
```

## Install the K3s cluster

```sh
uv run ansible-playbook k3s.orchestration.site
```

## Fetch and configure kubeconfig

```sh
uv run ansible-playbook k3s.orchestration.site --tags kubeconfig && uv run ansible-playbook fetch-kubeconfig.yml

source ~/.kube/k3s-env.sh
echo "$KUBECONFIG"
```

## Verify the cluster

```sh
kubectl get nodes -owide
```
