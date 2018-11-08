Created cluster 
C:\Users\RajKumarBhakthavacha>ccm status
Cluster: 'test1'
----------------
node1: DOWN (Not initialized)
node2: DOWN (Not initialized)
node3: DOWN (Not initialized)

C:\Users\RajKumarBhakthavacha>ccm start
09:09:57,394 ccm ERROR Problem starting node1 (Timed out waiting for dirty_pid file.)
Traceback (most recent call last):
  File "c:\users\rajkumarbhakthavacha\appdata\local\programs\python\python37\lib\site-packages\ccmlib\node.py", line 1801, in __clean_win_pid
    raise Exception('Timed out waiting for dirty_pid file.')
Exception: Timed out waiting for dirty_pid file.

During handling of the above exception, another exception occurred:
Traceback (most recent call last):
  File "C:\Users\RajKumarBhakthavacha\AppData\Local\Programs\Python\Python37\Scripts\ccm.py", line 105, in <module>
    cmd.run()
  File "c:\users\rajkumarbhakthavacha\appdata\local\programs\python\python37\lib\site-packages\ccmlib\cmds\cluster_cmds.py", line 491, in run
    allow_root=self.options.allow_root) is None:
  File "c:\users\rajkumarbhakthavacha\appdata\local\programs\python\python37\lib\site-packages\ccmlib\cluster.py", line 398, in start
    p = node.start(update_pid=False, jvm_args=jvm_args, profile_options=profile_options, verbose=verbose, quiet_start=quiet_start, allow_root=allow_root)
  File "c:\users\rajkumarbhakthavacha\appdata\local\programs\python\python37\lib\site-packages\ccmlib\node.py", line 696, in start
    self.__clean_win_pid()
  File "c:\users\rajkumarbhakthavacha\appdata\local\programs\python\python37\lib\site-packages\ccmlib\node.py", line 1832, in __clean_win_pid
raise Exception('Error while parsing <node>/dirty_pid.tmp in path: ' + self.get_path())
Exception: Error while parsing <node>/dirty_pid.tmp in path: C:\Users\RajKumarBhakthavacha\.ccm\test1\node1