```
kinit
klist
kpasswd
kdestroy
```

Hadoop:

`ssh -Y ns.phi.interactivesys.com`

if run hadoop task, go to hadoop

`ssh slave101`

---

Run a task on hadoop

`xhadoop 1.xml decode score < /dev/null >& decode.log &`

locally (you can see the log info more quickly. Debugging use)

`xhadoop -l 1.xml decode score < /dev/null >& decode.log &`

---

See the status: `jobs`
It might show like this
`[1]+  Running /home1/kevin.wang/scm/dev/isixcalibur/hadoop/bin/hadoop 1.xml decode score < /dev/null &>decode.log &
`
If you want to kill the job,
- if it's running locally, use `kill %1` or `kill -9 %1`
- if it's on hadoop, go to decode.log and find job_xxxxx the number, and use `mapred job -kill job_1483118488418_0350`

Or use

`mapred job -list`

