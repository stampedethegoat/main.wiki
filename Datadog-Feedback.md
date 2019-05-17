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

[Kenna Security - ](https://cl.ly/d58262/Image%202019-05-17%20at%2010.55.15%20AM.png)

[Citrine Informatics](https://cl.ly/d2658b/Image%202019-05-17%20at%2010.55.29%20AM.png)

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