<div align="center">
  <img src="https://raw.githubusercontent.com/kuack-io/kuack/main/static/logo-small.svg" alt="Kuack Logo" width="120" />
</div>

# Kuack

"If it looks like a Node, and it quacks like a Node... It's a Kuack Node!" 🦆

**Kuack** is a Virtual Kubelet provider that transforms browsers into Kubernetes worker nodes, enabling distributed computing at the edge using WebAssembly.

## Key Features

- **Virtual Kubelet Integration**: Works with standard Kubernetes APIs
- **Multi-Platform Support**: Same image runs on Linux nodes and browser agents
- **Fallback to Regular Nodes**: Pods can automatically failover to regular cluster nodes if no browser agents are available
- **Container2Wasm Support**: Run existing containers converted to WASM (see [c2w-examples](https://github.com/kuack-io/c2w-examples))
- **Zero Installation**: Works in any modern browser
- **Resource Aggregation**: Sums CPU, memory, and GPU from connected agents

## Links

- **Website**: <https://kuack.io>
- **Documentation**: <https://kuack.io/docs>
- **Main Repo**: <https://github.com/kuack-io/kuack>
