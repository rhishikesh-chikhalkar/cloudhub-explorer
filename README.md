# CloudHub Explorer

`cloudhub-explorer` is a parent workspace orchestrating the services that comprise the CloudHub platform via Git submodules.

## 📦 Repositories & Submodules

* **Frontend**: [`react-cloudhub-explorer-ui`](./react-cloudhub-explorer-ui) - React User Interface
* **Backend API**: [`python-cloudhub-explorer-api`](./python-cloudhub-explorer-api) - Python API Service
* **Streaming Service**: [`node-mega-stream-service`](./node-mega-stream-service) - Node.js Mega Stream Service

---

## 🚀 Getting Started

### 1. Clone with Submodules
To clone this project along with all nested services, run:
```bash
git clone --recurse-submodules https://github.com/rhishikesh-chikhalkar/cloudhub-explorer.git
```

If you have already cloned the repository without submodules:
```bash
git submodule update --init --recursive
```

### 2. Working with Submodules
To pull updates for all submodules at once:
```bash
git submodule update --remote --merge
```
