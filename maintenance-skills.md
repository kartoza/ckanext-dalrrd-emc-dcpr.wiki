This page lists the skills that a human operator is expected to have in order to be able to maintain the EMC system's production environment. It is being generated in scope of [issue #47](https://github.com/kartoza/ckanext-dalrrd-emc-dcpr/issues/47).

{Fill in with a list of skills and how they are useful for maintaining the system}

# Required Host OS Skills

If the host OS is Windows, the sysadmin is expected to be able to:
- Perform Windows maintenance update
- Understand how to operate Hyper-V VM (stop, restart, modify resources)
- Understand how to operate WSL2 (start, restart, shell navigation)
- Understand how to use Firefox browser
- Understand how to use Visual Studio Code (for file editing and k8s extension access, not for coding)
- Know how to use Linux shell, like bash, to execute maintenance/operation command

# Required Container/Kubernetes skills

Most interaction with the production environment were done via Kubernetes API Server. It is very useful to have these skills:
- Understand how to use `systemctl` to start/stop Linux services, such as docker
- Understand how to use `kubectl`

Since most of the operation regarding Kubernetes cluster were standardized, alternatives of operating the cluster using kubectl:
- GUI interaction using Visual Studio Code and k8s extension
- Executing common operation shell script provided by us
- Install Rancher as Kubernetes Dashboard accessible via web browser and provides instruction using web UI  interaction.