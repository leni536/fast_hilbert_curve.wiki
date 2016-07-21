# Code size

The fast_hilbert_curve function compiles to 36 instructions without any branches. It heavily takes advantage of the SSE4.2's popcnt and BMI2's pext and pdep to avoid loops (or large unrolled loops).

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
	movabsq	$6148914691236517205, %rsi
	pext	%rsi, %rdi, %rsi
	pext	%rax, %rdi, %rdi
	movl	%edi, %edx
	movl	%edi, %ecx
	orl	%esi, %edx
	andl	%esi, %ecx
	movl	$1431655765, %eax
	notl	%edx
	pdep	%edx, %r9d, %r10d
	pdep	%edx, %eax, %r8d
	pdep	%ecx, %r9d, %r9d
	subl	$1, %r8d
	popcntq	%rdx, %rdx
	pdep	%ecx, %eax, %eax
	andl	$1, %edx
	subl	$1, %eax
	popcntq	%rcx, %rcx
	andl	$1, %ecx
	subl	%r9d, %eax
	subl	$1, %edx
	subl	%r10d, %r8d
	subl	$1, %ecx
	xorl	%r8d, %edx
	xorl	%eax, %ecx
	xorl	%edx, %edi
	xorl	%ecx, %edx
	andn	%edx, %esi, %eax
	xorl	%eax, %edi
	xorl	%edi, %esi
	movl	%edi, %eax
	salq	$32, %rsi
	orq	%rsi, %rax
	ret
```

It might be possible to micro-optimize this generated assembly code too.

# Speed

I'm pretty bad at benchmarks. I ran "time ./speed.elf" (source: src/tests/speed.c) on a DO $5/mo. instance. It calculates the first 10^8 points of the Hilbert curve (and throws them away), the calculation is typically around 1 second. So the calculation of single point is ~10ns.