# Code size

The fast_hilbert_curve function compiles to 40 assembly instructions (including ret). There are branches, but they only jump forward.

The command line to generate an assembly listing:

```bash
$ gcc -S -o fast_hilbert.lst -O2 -march=haswell -I include/ src/fast_hilbert_curve.c
```

The relevant lines from fast_hilbert.lst:

```assembly
fast_hilebert_curve:
.LFB4859:
	.cfi_startproc
	movabsq	$-6148914691236517206, %rax
	movl	$-1431655766, %r9d
	movabsq	$6148914691236517205, %rdx
	pext	%rdx, %rdi, %rdx
	pext	%rax, %rdi, %rdi
	movl	%edi, %eax
	movl	%edi, %ecx
	orl	%edx, %eax
	movl	$1431655765, %r8d
	andl	%edx, %ecx
	notl	%eax
	pdep	%eax, %r9d, %r9d
	movl	%r9d, %esi
	pdep	%eax, %r8d, %r8d
	popcntq	%rax, %rax
	subl	%r8d, %esi
	testb	$1, %al
	je	.L3
	leal	-1(%r8), %esi
	subl	%r9d, %esi
.L3:
	movl	$-1431655766, %r8d
	movl	$1431655765, %r9d
	pdep	%ecx, %r8d, %r8d
	movl	%r8d, %eax
	pdep	%ecx, %r9d, %r9d
	popcntq	%rcx, %rcx
	subl	%r9d, %eax
	andl	$1, %ecx
	je	.L5
	leal	-1(%r9), %eax
	subl	%r8d, %eax
.L5:
	xorl	%esi, %edi
	xorl	%eax, %esi
	andn	%esi, %edx, %eax
	xorl	%eax, %edi
	xorl	%edi, %edx
	movl	%edi, %eax
	salq	$32, %rdx
	orq	%rdx, %rax
	ret
```

It might be possible to micro-optimize this generated assembly code too.