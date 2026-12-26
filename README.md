<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:163a5f,50:1e4d7b,100:2563eb&height=175&section=header&text=Rajendra%20Jat&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Senior%20Software%20Engineer%20%C2%B7%20Production%20Support%2C%20Linux%20%26%20Cloud%20%C2%B7%20SRE%20Automation&descSize=16&descAlignY=62" width="100%" />

<a href="https://www.linkedin.com/in/rajendrajat/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:rajendrajat022@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Pune%2C%20India-Open%20to%20SRE%20%7C%20Cloud%20Support%20%7C%20DevOps-16A34A?style=for-the-badge"/>

</div>

---

### About Me

```yaml
role: Senior Software Engineer (Enterprise Production Support & Linux Systems)
focus: Incident Response · Root Cause Analysis · Cloud & SRE Automation
diagnostics: DNS · TCP/IP · SSL/TLS (SNI) · Proxy · SSO · Wireshark · Fiddler · ProcDump
cloud_and_iac: AWS (VPC, EC2, IAM, SSM, S3) · Azure (AZ-900) · Terraform · Ansible
observability: Prometheus · Alertmanager · Grafana · Docker · Kubernetes · GitHub Actions
```

I own complex, customer-impacting production incidents across application, network, identity, and Linux server layers—and build automation to catch failures faster, preserve diagnostic evidence, and eliminate repetitive manual triage.

---

### Flagship AWS & SRE Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">AWS SRE Auto-Remediation &amp; Auto-RCA</h4>
      <p align="center">
        <a href="https://github.com/rajendrajat/aws-sre-auto-remediation">
          <img src="https://raw.githubusercontent.com/rajendrajat/aws-sre-auto-remediation/main/docs/auto-remediation-demo.gif" alt="AWS SRE Auto-Remediation Demo" width="100%"/>
        </a>
      </p>
      <ul>
        <li><strong>Infra:</strong> Custom AWS VPC (<code>10.0.0.0/16</code>), S3 remote state (<code>use_lockfile</code>), IAM SSM Session Manager (<strong>SSH Port 22 closed</strong>) via <strong>Terraform</strong> + <strong>Ansible</strong>.</li>
        <li><strong>Self-Healing:</strong> Prometheus &amp; Alertmanager trigger a Python webhook that saves container logs, state &amp; disk metrics <em>before</em> restarting safely (60s cooldown).</li>
        <li><strong>CI/CD:</strong> <code>pytest</code>, Ansible syntax check, <code>terraform validate</code>, Docker builds &amp; Trivy scan.</li>
      </ul>
      <p align="center">
        <a href="https://github.com/rajendrajat/aws-sre-auto-remediation">
          <img src="https://img.shields.io/badge/Source_&_Logs-GitHub-181717?style=flat-square&logo=github"/>
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">Network, DNS &amp; TLS Synthetic Probe</h4>
      <p align="center">
        <a href="https://github.com/rajendrajat/net-tls-synthetic-probe">
          <img src="https://raw.githubusercontent.com/rajendrajat/net-tls-synthetic-probe/main/docs/grafana-dashboard.png" alt="Network & TLS Synthetic Probe Grafana" width="100%"/>
        </a>
      </p>
      <ul>
        <li><strong>4-Layer Probe:</strong> Fail-fast Python diagnostics (<code>DNS &rarr; TCP &rarr; SSL/TLS SNI &amp; cert expiry &rarr; HTTP/proxy</code>) exposing custom Prometheus <code>/metrics</code>.</li>
        <li><strong>Observability:</strong> Auto-provisioned Grafana dashboard tracking endpoint uptime, cert days remaining, and per-layer latency.</li>
        <li><strong>Deployment &amp; CI:</strong> Provisioned on AWS EC2 via <strong>Terraform</strong> + Docker Compose, with mocked <code>pytest</code> &amp; Trivy CVE scans.</li>
      </ul>
      <p align="center">
        <a href="https://github.com/rajendrajat/net-tls-synthetic-probe">
          <img src="https://img.shields.io/badge/Source_&_Dashboard-GitHub-181717?style=flat-square&logo=github"/>
        </a>
      </p>
    </td>
  </tr>
</table>

> Also check out [**Enterprise Browser & Network Diagnostics Toolkit**](https://github.com/rajendrajat/Browser-tools) and [**Kubernetes Monitoring Lab**](https://github.com/rajendrajat/k8s-monitoring-lab).

---

### Core Technical Stack

| Domain | Technologies |
|---|---|
| **Cloud & Identity** | `AWS (VPC, EC2, IAM, SSM, S3, Lambda)` · `Azure (AZ-900)` · `Entra ID` · `Intune` · `GPO` |
| **IaC & Automation** | `Terraform` · `Ansible` · `Python` · `Bash` · `SQL` |
| **Containers & CI/CD** | `Docker` · `Docker Compose` · `Kubernetes` · `GitHub Actions` · `Trivy` |
| **Observability & RCA** | `Prometheus` · `Alertmanager` · `Grafana` · `Wireshark` · `Fiddler` · `ProcDump` · `Net-Export` |
| **OS & Networking** | `Ubuntu` · `Rocky Linux` · `CentOS` · `KVM` · `DNS` · `TCP/IP` · `SSL/TLS` · `Proxy` · `SSO` |

---

### GitHub Activity

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=rajendrajat&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" width="54%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=rajendrajat&theme=tokyonight&hide_border=true&layout=compact" width="42%" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=rajendrajat&theme=tokyo-night&hide_border=true&area=true" width="96%" />
</div>
