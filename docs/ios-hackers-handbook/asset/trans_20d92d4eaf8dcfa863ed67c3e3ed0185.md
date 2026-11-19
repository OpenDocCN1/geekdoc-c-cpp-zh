

rebooting, 309

redis.py, 133

redsn0w
  - booting ramdisk, 61-62
  - building ramdisk, 59
  - jailbreaking, see jailbreaking
  - kernel debugging, 252
  - kernel heap buffer overflows, 285
  - patching vulnerability into kernel, 270

reduced attack surface, 5-6

reduced instruction set computer (RISC) architecture, 220

regions, RWX, see RWX (readable, writable, and executable regions)

regions, system allocator, 188-189

registers
  - ARM basics, 220
  - exfiltrate file content payload, 235
  - paniclog, 252

registration, TrustedBSD, 122-123

Remote Management details screen, 44

removing configuration profiles, 25-26

Request-Line, 142-143

resource limits, 270-271

restoreStack, 234

return-into-libc, 222-223

return-oriented programming (ROP), see ROP (return-oriented programming)

REX (Real-time Executive System), 337-338

RFC 3882 Cryptographic Message Syntax (CMS), 16

RFX daughterboards, 331

RISC (reduced instruction set computer) architecture, 220

rlimit, 271

root
  - bundle installation, 308
  - jailbreaking, 303

root user
  - kernel exploitation, 269
  - privilege escalation, 310
  - userland jailbreaks, 301

ROP (return-oriented programming)
  - ARM basics, 220-222
  - ASLR challenges, 211-213
  - attacking inside MobileSafari, 94
  - automating payload construction, 230-232
  - DEP and, 7-8
  - exfiltrate file content payload, 235-242
  - heap bugs and, 224
  - introduction, 222-224
  - Mandatory Code-Signing and, 70
  - manually constructing payload, 225-230
  - overview, 219
  - Pwn2Own 2010, 13
  - summary, 247
  - testing payloads, 232-235
  - using to chain two exploits, 242-247
  - reasons for jailbreakMe v3, 243-245

RR (Resource Management), 330

RTOS (real-time operating system) defined, 328

underneath the stacks, 335-342

*rules* vector, 120, 126

RVDS (RealView Suite), 344

RWX (readable, writable, and executable) regions
  - altering iOS shellcode, 96-101
  - attacking inside MobileSafari, 94
  - MAP_JIT bug, 95-96
  - MobileSafari and, 91

### S

s_byte primitive, 172

s_size primitive, 171-172

s_string primitive, 172-173

Safari
  - fuzzing, 144-148
  - Quick Look fuzzing, 153
  - tools for debugging heap manipulation code, 206

Saffron
  - automating ROP payload construction, 231
  - exploitation, 212
  - JailBreakMe v3, 242-247

Saffron-dump.py, 247

Saffron-ROP-dump.py, 247

Sandbox, 70

Sandbox Profile Language (SBPL)
  - sandboxing apps, 111-116
  - user space library implementation, 111-116

sandbox_init extensions, 113-116

how sandboxing impacts App Store vs. platform apps, 133

sandboxing apps, 110-112

user space library implementation, 117-119

SANDBOX_NAMED, 110-111

sandbox
  - extracting sandboxes, 129-130
  - how profile bytecode works, 126
  - understanding sandboxing, 108-109

sandboxing
  - apps, 109-116
  - handling configuration from user space, 123-124
  - iOS 4, 124
  - how profile bytecode works, 126-133
  - impact on App Store vs. platform applications, 133-137
  - implementing TrustedBSD, 121-123
  - in iOS security architecture, 8
  - jailbreaking and, 298
  - into the Kernel, 121
  - kernel patches, 322-324
  - overview, 107
  - overwriting, 272
  - policy enforcement, 125-126
  - SpyPhone and, 12-13
  - summary, 137-138
  - understanding, 108-109
  - understanding implementation, 116-117
  - user space library implementation, 117-121

Sandbox_next, 108-109

SAPI (Service Access Point Identifier), 330

Satisfiability Modulo Theory (SMT), 231-232

sb_evaluae(), 322-323

SBPL (Sandbox Profile Language)
  - sandboxing apps, 111-116
  - user space library implementation, 111-116

sbx_cred_label_update_execve, 133-137

SCEP (Simple Certificate Enrollment Protocol) server, 28

Scheme scripts, 119-120

Scptd, 19, 28

Seatbelt, 108

Secure Shell (SSH) server, 61-62

Secure Socket Layer (SSL), 30-31

security_mac_proc_enforce, 312-313

sockets, 166

SerialKDPProxy, 253-254

Service Access Point Identifier (SAPI), 330

setgroups(), 255-256

setproperty(), 265-266

setsockopt(), 262-263

S-Gold 2, 328-329

shellcode
  - altering iOS, 96-101
  - attacking inside MobileSafari, 94
  - exfiltrate file content payload, 235-242
  - ROP introduction, 222-223
  - stripped down iOS, 6
  - using ROP to chain two exploits, 242-247

Short Message Service Center (SMSC)
  - defined, 163-164
  - fuzzing SMS, 165-166

Short Message Service (SMS) see SMS

SMS
  - (Short Message Service)
  - (Short Message Service), 330

SMS (Short Message Service)
  - attacks on iOS 2, 10
  - defined, 330
  - understanding security threats, 5

SMS fuzzing
  - basics, 163-165
  - focusing on PDU mode, 165-166
  - generating on PDU mode, 165-166
  - generational-based fuzzing with Sulley, 170-175
  - iOS fuzzing, 175-177
  - monitoring SMS, 177-181
  - overview, 162
  - SMS bugs, 182-184
  - specification-guided fuzz testing, 348
  - using other types of UDH data, 169-170
  - using PDUspy, 167
  - using UDH information, 167-168
  - working with concatenated messages, 168

signatures
  - AMFI binary trust cache, 319-320
  - application signing, 78-79
  - how they are enforced on processes, 84-88
  - signed pages, 88-89
  - signing information, 80-84

Sigwald, Jean, 55

Silverman, Pete, 347

SIM Application Toolkit (STK), 346-347

SIM cards, 327

Simple Certificate Enrollment Protocol (SCEP) server, 28

simulator, fuzzing with, 155-158

sleep, 236

small object allocation, 201-202

small object deallocation, 202

small regions, 188

smart fuzzing, 142-143

SpringBoard
  - fuzzing MobileSafari, 159
  - monitoring SMS, 177

SpyPhone, 12-13

SS (Supplementary Services), 330

SSH (Secure Shell) server, 61-62

SSL (Secure Socket Layer), 30-31

stack buffer overflows
  - kernel state reparation, 310
  - local, 348-350

stack traces, 345-346

stack-related bugs
  - exploitation and, 185
  - exploiting kernel stack overflows, 279-285
  - ROP introduction, 223-224
  - RTOSes underneath the stacks, 335-342

start_addr, 339

stat, 236

state of heap
  - detecting kernel, 293-294
  - kernel Heap Feng Shui, 291
  - reparation, 309-310

state variables, 263

static analysis, 347

static trust cache, 83

stdout, 174

staleFile_rop_3_1_3_gs, 236

Storm8, 11-12

strings
  - exploiting arithmetic vulnerabilities, 208-209
  - Pwn2Own 2010, 213
  - structure of kernel, 249-250

suid
  - bundle installation, 308
  - jailbreaking filesystem, 304

Sulley generation-based fuzzing, 170-175

superclass, 258-259

Supplementary Services (SS), 330

suspend_t, 339

Sutton, Michael, 145

SVC, 222

symbols
  - locating system call tables, 272-273
  - PPT fuzzing, 160-162

sync(), 309

sysctl, 252

sysctl variable
  - finding vulnerabilities in kernel extensions, 263-264
  - kernel patching, 312-313
  - privilege escalation, 311

sysent, 272-273

system allocator. see iOS system allocator

system calls
  - arbitrary code execution, 278
  - arbitrary memory overwrite, 272-273
  - ARM conventions, 221-222

SMSC (Short Message Service Center)
  - defined, 163-164
  - fuzzing SMS, 165-166
  - SMS-DELIVER format, 165
  - SMS-SUBMIT format, 165

SMT (Satisfiability Modulo Theory), 231-232

sock, 226-229

soft updates, 346-347

Solar Designer, 222-223

spans, 201

specification-guided fuzz testing, 348

SpringBoard
  - fuzzing MobileSafari, 159
  - monitoring SMS, 177

SpyPhone, 12-13

SS (Supplementary Services), 330

SSH (Secure Shell) server, 61-62

SSL (Secure Socket Layer), 30-31

stack buffer overflows
  - kernel state reparation, 310
  - local, 348-350

stack traces, 345-346

stack-related bugs
  - exploitation and, 185
  - exploiting kernel stack overflows, 279-285
  - ROP introduction, 223-224
  - RTOSes underneath the stacks, 335-342

start_addr, 339

stat, 236

state of heap
  - detecting kernel, 293-294
  - kernel Heap Feng Shui, 291
  - reparation, 309-310

state variables, 263

static analysis, 347

static trust cache, 83

stdout, 174

staleFile_rop_3_1_3_gs, 236

Storm8, 11-12

strings
  - exploiting arithmetic vulnerabilities, 208-209
  - Pwn2Own 2010, 213
  - structure of kernel, 249-250

suid
  - bundle installation, 308
  - jailbreaking filesystem, 304

Sulley generation-based fuzzing, 170-175

superclass, 258-259

Supplementary Services (SS), 330

suspend_t, 339

Sutton, Michael, 145

SVC, 222

symbols
  - locating system call tables, 272-273
  - PPT fuzzing, 160-162

sync(), 309

sysctl, 252

sysctl variable
  - finding vulnerabilities in kernel extensions, 263-264
  - kernel patching, 312-313
  - privilege escalation, 311

sysent, 272-273

system allocator. see iOS system allocator

system calls
  - arbitrary code execution, 278
  - arbitrary memory overwrite, 272-273
  - ARM conventions, 221-222

### T

T1, 242-247

tainted, 86-87

tar
  - bundle installation, 308
  - installing base utilities, 306

task ports, 320-321

task_for_pid, 320-321

tasks, 336-337

TCMalloc
  - exploiting arithmetic vulnerabilities, 206-211
  - exploiting object lifetime issues, 211
  - obtaining predictable heap layout, 202-204
  - taming, 202
  - tools for debugging heap manipulation code, 204-206
  - understanding, 200-202

TCP ports, 27-28

tcprelay.sh, 62

TDMA (Time Division Multiple Access), 329-330

test cases
  - converting fuzzer, 174-175
  - fuzzing MobileSafari, 158
  - fuzzing Safari, 144-145
  - submitting and monitoring, 143-144

test (1), 181

