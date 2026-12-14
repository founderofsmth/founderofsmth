<a href="https://pirs.host/en/">
  <picture>
    <source media="(max-width: 575px)" srcset="./mobile.svg">
    <img src="./network.svg" width="100%" alt="Danila T · Network engineering at PIRS">
  </picture>
</a>

I work on routing and cloud infrastructure at [ESIMPSON](https://esimpson.org/), where we build [PIRS](https://pirs.host/en/).

A site can return `200 OK` on home broadband and time out on mobile data. We built [PIRS Check](https://pirs.host/check/) to compare reachability across mobile and fixed networks in different regions of Russia.

### Open source

**[Terraform provider](https://github.com/pirs-host/terraform-provider-pirs)** · Go  
Provision PIRS servers and manage SSH keys, projects and firewall rules in HCL.

**[Ansible collection](https://github.com/pirs-host/ansible-collection-cloud)** · Python  
Use `pirs.cloud` to build a live inventory and target hosts by region, project or tag.

**[Domain Connect](https://github.com/Domain-Connect/Templates/pull/3814)** · DNS  
I contributed the `pirs.host/email` template to automate DKIM, SPF and DMARC setup for PIRS Email.

[API docs](https://pirs.host/developers/) · [PIRS on GitHub](https://github.com/pirs-host) · [Status](https://pirs.host/status/)
