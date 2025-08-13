# Exposing SSH for Gitlab on a Rancher Cluster

## The Problem

You’ve set up GitLab, your repos are ready, your CI/CD pipeline is polished… and then you try to push over SSH.
Nothing. No connection. No progress. Just frustration.

The problem?
You can’t SSH into GitLab or push code over SSH because there’s **no ingress over the SSH port**. Yes, you might already have ingress configured for web traffic, but that doesn’t automatically mean you can reach the `gitlab-shell`. The SSH service isn’t exposed to your network.

### Understanding the Reasoning

Here’s the short version:

- **Current state**: You have ingress for HTTP/HTTPS, so you can browse GitLab in your browser.
- **Missing piece**: gitlab-shell (which handles SSH connections) is not accessible externally.
- **Why**: The service isn’t exposed, so SSH traffic never reaches it.

To fix this, we need to make gitlab-shell reachable over your network — and that means exposing it through a **LoadBalancer** and ensuring it’s available at the network level.

## The Fix — Overview
We’ll solve this in a few steps:
1. Expose pods to the network so they can be reached.
1. Create a LoadBalancer for the gitlab-shell service.
1. Port forward the SSH traffic from your network to the LoadBalancer.

Once this is in place, you’ll be able to connect and push using SSH like a champ.
## Step-by-Step Guide
We’ll be using MetalLB to provide LoadBalancer functionality in a bare-metal Kubernetes environment.

### 1. Install MetalLB

Add the MetalLB Helm chart repository:
```bash
helm repo add metallb oci://registry-1.docker.io/bitnamicharts/metallb
```
or just add it through the Rancher UI
`oci://registry-1.docker.io/bitnamicharts/metallb`

Then install it with default values:
```bash
helm install metallb metallb/metallb
```
or install it through the Rancher UI...

### 2. Configure the IP Address Pool

Create an IPAddressPool so MetalLB knows which IP addresses it can use for LoadBalancers.
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: ssh-pool
  namespace: metallb
spec:
  addresses:
    - 192.168.xx.yy-192.168.xx.zz
    - 192.168.vv.ww
```


Create this configuration:
```bash
kubectl create -f ipaddresspool.yaml
```

### 3. Set Up Layer 2 Advertisement

This step ensures the LoadBalancer IPs can be announced on your network.
```yaml
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: network-advertisement
  namespace: metallb
```

Create it:

```bash
kubectl create -f l2advertisement.yaml
```

### 4. Port Forward on Your Network
Assuming you have pfSense

On pfSense or your firewall/router:
- Go to **DHCP Server / OPT 1(Your Network)**
- Validate your specified IPs in the MetalLB pool are static on that network
- Go to **Firewall / NAT**
- Add a rule to **expose SSH port (22)** to the LoadBalancer’s IP.

This lets SSH traffic from outside reach the LoadBalancer.

### 5. Update GitLab’s values.yaml

In your GitLab Helm chart configuration, set the gitlab-shell service to use a LoadBalancer and listen on port 22:
```yaml
gitlab:
  gitlab-shell:
    service:
      type: LoadBalancer
      externalPort: 22
```

Apply the changes:

```bash
helm upgrade gitlab gitlab/gitlab -f values.yaml
```

or do it through the Rancher UI, by editing the deployed chart.

### 6. Verify the Service

Check that the LoadBalancer service is created and assigned an external IP:
```bash
kubectl get svc -n gitlab
```

You should see something like:
```console
gitlab-shell   LoadBalancer   192.168.50.3   <none>   22/TCP   10m
```

### 7. Test the SSH Connection

1. Create an SSH key (skip if you already have one):
Run the following in your terminal:
```bash 
ssh-keygen -t ed25519 -C "your_email@example.com" 
```
- When prompted for a file location, press Enter to accept the default (~/.ssh/id_ed25519). 
- You can set a passphrase for extra security, or leave it empty for no passphrase.

If your system doesn’t support Ed25519, use RSA:
```bash 
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
2. Add your SSH key to the SSH agent:
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
3. Copy the SSH public key:
```bash
cat ~/.ssh/id_ed25519.pub
```
Copy the entire output.
4. Add the key to your GitLab account:
- Go to **User Settings → SSH Keys** in GitLab.
- Paste the key into the “Key” field.
- Give it a title and click **Add key**.

5. Update your repo’s URL to use SSH:
```bash
git remote set-url origin git@gitlab.example.com:namespace/project.git
```

6. Push your code:
```bash 
git push 
```

If everything is set up correctly, you should now be able to push over SSH without any issues.

## Conclusion

With MetalLB providing LoadBalancer support, a configured IP address pool, and proper firewall port forwarding, your GitLab SSH setup should now be fully functional. No more workarounds — just a clean, direct SSH connection to your repos.

# Resources
- [MetalLB Docs](https://metallb.io/)
- [GitLab Docs](https://docs.gitlab.com/)
- [Youtube Video]()
