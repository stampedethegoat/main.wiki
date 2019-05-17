[SalesLoft - 206637](https://cl.ly/fd830d/Image%202019-05-17%20at%203.48.12%20PM.png)

```
Hi Moshe,

Thank you for your patience.

It looks like there is a workaround to get the static pod IPs. You would need to create a dummy container to be able to do this.

Here's an example manifest of what this would look like, note that this can be deployed on any node where the agent runs, so long as it can reach the dummy container.
# This daemonset is a workaround for datadog's inability to "autodiscover" static pods
# (pods created by kubelet rather than the kubernetes scheduler)
# This affects pods that Kops defines in /etc/kubernetes/manifests, including etcd
# See https://github.com/kubernetes/kubernetes/issues/61717
apiVersion: extensions/v1beta1
kind: DaemonSet
metadata:
  namespace: kube-system
  name: datadog-etcd-dummy
  labels:
    k8s-app: datadog-etcd-dummy
spec:
  updateStrategy:
    type: RollingUpdate
  template:
    metadata:
      annotations:
       ad.datadoghq.com/dummy.check_names: '["etcd"]'
        ad.datadoghq.com/dummy.init_configs: '[{}]'
        ad.datadoghq.com/dummy.instances: '[{}]'
      labels:
        k8s-app: datadog-etcd-dummy
    spec:
      nodeSelector:
        node-role.kubernetes.io/master: ""
      tolerations:
      - effect: NoSchedule
        key: node-role.kubernetes.io/master
      - key: CriticalAddonsOnly
        operator: Exists
      containers:
      - name: dummy
        image: gcr.io/google_containers/etcd:2.2.1
        command: ["/bin/sh"]
        args:
        - -c
        - while :; do sleep 2073600; done
        resources:
          requests:
            memory: 20Mi
            cpu: 10m
          limits:
            memory: 20Mi
            cpu: 100m

Let me know if that works, I have another sample manifest that uses prometheus instead of etcd​ that I can send if needed.

Best Regards,

Ben‍
```

[Starbucks - 173370](https://cl.ly/5787a6/Image%202019-05-17%20at%2011.02.03%20AM.png)
```
Hi Will, 

Thank you for your response.

I'm speaking with Greg as I type this and want to make sure that centralizing his ticket here is okay.

I also want to bring up #174209 that my colleague, Morsallin has responded. Have you gotten the chance to read the response and respond? 

If so, I'll speak with Morsallin and see if centralizing the tickets to here makes sense.

However, this might wait until end of the day or on early Monday just to get everybody synced up and on the same page, since they are all different issues and I want to make sure that I understand what's going on. 

I hope you can understand.

Best Regards,

Ben‍
```


[PMI Contracted - 191928](https://cl.ly/930bf4/Image%202019-05-17%20at%2010.57.57%20AM.png)
```
Hi Jerod, 

Thank you for your patience. I think Devon has reached out to you on a separate thread. Apologies for the delay on the reply but I just now had the time to take a look at the logs that you submitted earlier in the day. Thank you for that.

I took a look at the logs that got generated and I got an error which says that user it@patreon.com​ cannot login because the org does not have SAML enabled. Yet I know for sure that you have SAML enabled based on this page. 
https://app.datadoghq.com/saml/saml_setup

On top of that, I know that you mentioned admins can access via SAML so what I will do is  submit an escalation in regards to this issue. The Engineering team will take a look at this and I will let you know when they have an update.

Again, thank you for your patience.

Best Regards,

Ben‍
```

[Kenna Security - 2015148](https://cl.ly/4e1326/Image%202019-05-17%20at%2011.05.38%20AM.png)
```
Hi Tommy, 

Thank you for the flare.

It looks like there is a auto_conf​ which deals with Auto-discovery (or Service Discovery in agent v5)
https://docs.datadoghq.com/agent/guide/agent-5-autodiscovery/#pagetitle

Also, in the logs I see this log here which indicates that the agent is pulling information from an EC2 instance:
https://cl.ly/de7e3ca9522b/Image%202019-02-27%20at%202.14.17%20PM.png

How did he install the agent? If he installed it straight onto his host with the one-liner here, it shouldn't add any AWS integrations automatically.
https://app.datadoghq.com/account/settings#agent/fedora

One theory I have is that It looks like Service Discovery might have "picked up " EC2 instances somewhere on the integration. I am curious on how the agent might have triggered that ec2-hostname.

Does 
'ec2-hostname': 'ip-10-0-0-72.us-west-2.compute.internal'​ or 
'public-hostname': 'ec2-54-202-133-178.us-west-2.compute.amazonaws.com'
look familiar to your team? That's what I found in the logs that relates to AWS.

Best Regards,

Ben‍
```

[Cisco - Troubleshooting a monitors issue](https://cl.ly/4ac82a/Image%202019-05-17%20at%2010.55.45%20AM.png)

```
Hi Jevalcke, 

Thank you for your patience here.

I took a look at the original monitor and it looks like it is behaving like the other 2 cloned monitors.

I spoke with the Monitors team and it looks like the reason why it was behaving differently was that at the time of the creation of the first monitor, the 2 hosts that it was reporting entered into an evaluation and hence showed up in the UI:

https://cl.ly/9cc509/Image%202019-05-08%20at%202.14.57%20PM.png

But when the monitor was cloned, it didn't receive a valid evaluation. If you took a look at all 3 monitors now, they are all behaving the same:

https://app.datadoghq.com/monitors/9773474
https://app.datadoghq.com/monitors/9775313
https://app.datadoghq.com/monitors/9777263

One of the explanations that I can think of is that because aws.vif_num​ is a sparse metric, it was not evaluated properly. Can you try and change the timeframe to 1 hour and set Do Not Require on a full window of evaluation?

https://cl.ly/889170/Image%202019-05-08%20at%202.18.22%20PM.png

Hope that helps! Let me know if you have any additional questions.

Best Regards,

Ben
```