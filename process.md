# 1.进程的创建  
###  1.1创建的种类:
```python
int sys_fork(struct pt_regs *regs);

int sys_vfork(struct pt_regs *regs);

long sys_clone(unsigned long clone_flags, unsigned long newsp,
	  void __user *parent_tid, void __user *child_tid, struct pt_regs *regs);

int kernel_thread(int (*fn)(void *), void *arg, unsigned long flags);
```
