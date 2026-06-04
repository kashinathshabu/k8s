# SNMP DaemonSet for Kubernetes

Deploy SNMP on every Kubernetes node using a DaemonSet.

## Apply

```bash
kubectl apply -f snmp.yaml
```

## Manifest

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: snmp

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: snmpd-config
  namespace: snmp
data:
  snmpd.conf: |
    # Listen on all interfaces
    agentAddress udp:161

    # Community string (replace with your own)
    rocommunity public 0.0.0.0/0

    # System details
    sysLocation datacentre

    # Report all disks from the host
    includeAllDisks 10%

    # Enable per-disk I/O statistics
    diskio

---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: snmpd
  namespace: snmp
spec:
  selector:
    matchLabels:
      app: snmpd
  template:
    metadata:
      labels:
        app: snmpd
    spec:
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet

      containers:
      - name: snmpd
        image: polinux/snmpd:latest

        securityContext:
          privileged: true

        ports:
        - containerPort: 161
          hostPort: 161
          protocol: UDP

        volumeMounts:
        - name: snmpd-config
          mountPath: /etc/snmp

        - name: host-proc
          mountPath: /proc
          readOnly: true

        - name: host-sys
          mountPath: /sys
          readOnly: true

        - name: host-root
          mountPath: /host
          readOnly: true

      volumes:
      - name: snmpd-config
        configMap:
          name: snmpd-config

      - name: host-proc
        hostPath:
          path: /proc

      - name: host-sys
        hostPath:
          path: /sys

      - name: host-root
        hostPath:
          path: /

      tolerations:
      - operator: Exists
```

## Verify Deployment

```bash
kubectl get daemonset -n snmp
kubectl get pods -n snmp -o wide
```

## View Logs

```bash
kubectl logs -n snmp <pod-name>
```

## Test SNMP

```bash
snmpwalk -v2c -c public <NODE_IP> system
```

## Cleanup

```bash
kubectl delete daemonset snmpd -n snmp
kubectl delete configmap snmpd-config -n snmp
kubectl delete namespace snmp
```

## Notes

- Uses `hostNetwork: true` to expose SNMP directly on the node IP.
- Mounts host `/proc` and `/sys` to collect node-level metrics.
- `diskio` enables disk I/O statistics.
- Replace `public` with a secure community string before production use.
- Consider using SNMPv3 for enhanced security.
