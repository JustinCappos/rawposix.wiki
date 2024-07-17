Due to RawPOSIX only redirecting the syscall interface of the NaCl runtime in the Lind project directly to the kernel, targeted testing based on RustPOSIX requires modifications. Currently, our development process has only tested the most basic system calls inside RawPOSIX. 

The detailed test procedures for RawPOSIX can be found below, and the instructions for running them are available [here](https://github.com/Lind-Project/safeposix-rust/wiki/Testing-and-Debugging).  

Therefore, at this stage, we recommend using [the Lind general test suite](https://github.com/Lind-Project/lind_project/wiki/Lind's-Test-Suite) for testing.

### FS:

```
ut_lind_fs_open();
ut_lind_fs_fork();
ut_lind_fs_simple(); 
rdwrtest();
ut_lind_fs_broken_close();
ut_lind_fs_dir_chdir();
ut_lind_fs_dup();
ut_lind_fs_dup2();
ut_lind_fs_fcntl();
ut_lind_fs_ioctl();
prdwrtest();
chardevtest();
ut_lind_fs_sem_fork();
```

### Network:

All tests in networking_tests.rs in test suite 
