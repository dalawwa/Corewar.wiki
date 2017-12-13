Testsuite for the VM is available with the command make diff (inside ./vm)

-> it compiles/asm every .s file inside ../tests/test_suite/ into a .cor  
-> it then runs our program and the original with the same set of commands on many different scenarios  
-> it redirects the previous results in 2 files on which we perform a diff  
-> successes are logged in ./vm/list_working, failures in ./vm/list_broken and both lists are concatenated in ./vm/diff_logs  