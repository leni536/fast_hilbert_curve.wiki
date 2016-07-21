# Code size

The fast_hilbert_curve function compiles to 36 instructions without any branches and takes up 86 bytes. It heavily takes advantage of the SSE4.2's popcnt and BMI2's pext and pdep to avoid loops (or large unrolled loops).

The command line to generate an assembly listing:

```bash
$ objdump -h -d --section=.text build/fast_hilbert_curve.o > disassembly.objdump 
```

The relevant lines:

```
0000000000000000 <fast_hilebert_curve>:
   0:	48 b8 aa aa aa aa aa 	movabs $0xaaaaaaaaaaaaaaaa,%rax
   7:	aa aa aa 
   a:	41 b9 aa aa aa aa    	mov    $0xaaaaaaaa,%r9d
  10:	48 be 55 55 55 55 55 	movabs $0x5555555555555555,%rsi
  17:	55 55 55 
  1a:	c4 e2 c2 f5 f6       	pext   %rsi,%rdi,%rsi
  1f:	c4 e2 c2 f5 f8       	pext   %rax,%rdi,%rdi
  24:	89 fa                	mov    %edi,%edx
  26:	89 f9                	mov    %edi,%ecx
  28:	09 f2                	or     %esi,%edx
  2a:	21 f1                	and    %esi,%ecx
  2c:	b8 55 55 55 55       	mov    $0x55555555,%eax
  31:	f7 d2                	not    %edx
  33:	c4 62 33 f5 d2       	pdep   %edx,%r9d,%r10d
  38:	c4 62 7b f5 c2       	pdep   %edx,%eax,%r8d
  3d:	c4 62 33 f5 c9       	pdep   %ecx,%r9d,%r9d
  42:	41 83 e8 01          	sub    $0x1,%r8d
  46:	f3 48 0f b8 d2       	popcnt %rdx,%rdx
  4b:	c4 e2 7b f5 c1       	pdep   %ecx,%eax,%eax
  50:	83 e2 01             	and    $0x1,%edx
  53:	83 e8 01             	sub    $0x1,%eax
  56:	f3 48 0f b8 c9       	popcnt %rcx,%rcx
  5b:	83 e1 01             	and    $0x1,%ecx
  5e:	44 29 c8             	sub    %r9d,%eax
  61:	83 ea 01             	sub    $0x1,%edx
  64:	45 29 d0             	sub    %r10d,%r8d
  67:	83 e9 01             	sub    $0x1,%ecx
  6a:	44 31 c2             	xor    %r8d,%edx
  6d:	31 c1                	xor    %eax,%ecx
  6f:	31 d7                	xor    %edx,%edi
  71:	31 ca                	xor    %ecx,%edx
  73:	c4 e2 48 f2 c2       	andn   %edx,%esi,%eax
  78:	31 c7                	xor    %eax,%edi
  7a:	31 fe                	xor    %edi,%esi
  7c:	89 f8                	mov    %edi,%eax
  7e:	48 c1 e6 20          	shl    $0x20,%rsi
  82:	48 09 f0             	or     %rsi,%rax
  85:	c3                   	retq   
```

It might be possible to micro-optimize this generated assembly code too.

# Speed

I'm pretty bad at benchmarks. I ran "time ./speed.elf" (source: src/tests/speed.c) on a DO $5/mo. instance. It calculates the first 10^8 points of the Hilbert curve (and throws them away), the calculation is typically around 1 second. So the calculation of single point is ~10ns.