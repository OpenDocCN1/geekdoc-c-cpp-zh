
### 6.2.1 Static Random Access Memory (SRAM)

The 32-KB SRAM is used to store users' program data and provides system stack and user stack spaces. To reduce the time required for read-modify-write (RMW) operations, the ARM® Cortex®-M4 provides bit-banding technology in the processor. With a bit-band-enabled processor, certain regions in the memory map (SRAM and peripheral space) can use address aliases to access individual bits in a single and atomic operation. This 32-KB SRAM space can be extended up to 500 MB.

### 6.2.2 Flash Memory

The 256-KB Flash Memory is used to store the user's program codes, exceptions, and interrupts vector tables. The exception and interrupt vector tables are located at the lower memory space starting from 0x0000.0000. To perform any programming for this flash memory, the Tiva™ C Series devices provide a user-friendly interface with three registers. Most erase or program operations are handled via these three registers: FlashMemory Address (FMA), FlashMemory Data (FMD), and FlashMemory Control (FMC).

Generally the Flash Memory is composed of the following units:

- 1. Flash Controls
- 2. 32-Word Flash Write Buffer
- 3. Flash Protection Unit
- 4. 256-KB Flash Memory Array

The 256-KB Flash memory array is controlled and managed by three units listed in 1–3.

When the system clock frequency is 40 MHz or below, each Flash memory unit is read in a single cycle. As the system clock is above 40 MHz, the prefetch buffer fetches two 32-bit words on each cycle. No wait states for sequential code. The Flash memory is organized as 256 sets of 1-KB blocks that can be individually erased. An individual 32-bit word can also be programmed to change bits from 1 to 0. In addition, a 32-word flash memory write buffer provides the ability to program or write 32 consecutive words in Flash memory in half the time of programming the words individually. Erasing a 1-KB block causes the entire contents of the block to be set to all 1s. The 256 1-KB blocks can be paired into 128 sets of 2-KB blocks that can be individually protected by the Flash Protection Unit.

The Flash Control unit is used to control the flash memory programming process, including the reading, writing (programming), or erasing operations. When performing writing or erasing operations, the following points need to be noted:

- Only an erasing operation can change bits' values from 0 to 1.
- A writing operation can only change bits from 1 to 0. If the write attempts to change a 0 to a 1, the write fails and no bits are changed.
- A flash operation can be started before entering the Sleep or Deep-Sleep mode (by using instruction WFI). It can also be completed while in a Sleep or Deep-Sleep period. If the Flash program/erase event comes in succession to EEPROM access, the Flash event gets completed after waking from Sleep/Deep-Sleep and is started after the wake-up.

During a Flash memory operation (writing, page erasing, or mass erasing), any access to the Flash memory is inhibited. As a result, instruction and literal fetches are held off until the Flash memory operation is done. If an instruction execution is required during a Flash memory operation, that instruction must be placed in the SRAM space and executed from there while the flash operation is in progress.

The basic operations of a flash memory include the reading, writing (programming), and erasing. Since the reading operation is very simple, we will pay more attention to the flash memory writing (programming) and erasing, and these belong to the flash control.

### 6.2.2.1 Basic Operations of the Flash Memory

The basic operations for a flash memory include the flash memory writing and erasing. The flash memory writing and erasing can be divided into two categories:

- Perform the flash memory normal writing and erasing operations under the control of the Flash Control.
- Perform flash memory blocks writing and erasing operations under the controls of the Flash Control and Flash Write Buffer.

The flash memory normal writing (programming) and erasing operations can be performed for either a 32-bit word or a 1-KB page in the flash memory space.

### Program or Write a 32-bit Word:

Perform the following operations to write (program) a 32-bit word in the flash memory:

- 1. Write source data to the FMD register.
- 2. Write the target address to the FMA register.
- 3. Write the flash memory write key and the WRITE bit to the FMC register. Depending on the value of the KEY bit in the BOOTCFG register, the value 0xA442 or 0x71D5 must be written into the WRKEY field for a Flash memory write to occur.
- 4. Poll the FMC register until the WRITE bit is cleared.

### Erase a 1-KB Page:

Perform the following operations to erase a 1-KB page in the flash memory:

- 1. Write the page address to the FMA register.
- 2. Write the flash memory write key and the ERASE bit to the FMC register. Depending on the value of the KEY bit in the BOOTCFG register, the value 0xA442 or 0x71D5 must be written into the WRKEY field for a Flash memory write to occur.
- 3. Poll the FMC register until the ERASE bit is cleared or, alternatively, to enable the programming interrupt using the PMASK bit in the FCIM register.

### Erase a Mass Block:

Perform the following operations to erase a mass block of the flash memory:

- 1. Write the flash memory write key and the MERASE bit to the FMC register. Depending on the value of the KEY bit in the BOOTCFG register, the value 0xA442 or 0x71D5 must be written into the WRKEY field for a Flash memory write to occur.
- 2. Poll the FMC register until the MERASE bit is cleared or, alternatively, to enable the programming interrupt using the PMASK bit in the FCIM register.

To perform flash memory blocks writing and erasing operations under the controls of the Flash Control and Flash Write Buffer, let's take a look at the 32-word flash memory write buffer.

### 6.2.2.2 The 32-Word Flash Memory Write Buffer

A 32-word write buffer provides the capability to perform faster write accesses to the Flash memory by programming two 32-bit words at a time, allowing 32 words to be programmed in the same time as 16 words would take. The data for the buffered write is written to 32 Flash Write Buffers (FWBn) registers (n = 0–31).

These flash buffer registers (FWB0–FWB31) are 32-words aligned with Flash memory. The so-called 32-word aligned address means that each register's address is an aligned offset address that is determined by bits [6:0] in the flash memory address register FMA. The values on bits [6:0] in the FMA must be 0 to provide a continuous 2^7 = 128-byte (32-word) space in the flash memory array where the 32-word can be written into. Therefore the register FWB0 corresponds to the address in bits [6:0] in the FMA, which is 0x00. The FWB1 corresponds to the address that equals bits [6:0] of FMA + 0x4 = (0x04) and so on. Only the FWBn registers that have been updated since the previous buffered Flash memory write operation can be written into the related flash array. The Flash Write Buffer Valid (FWBVAL) register shows which registers have been written since the last buffered Flash memory write validation operation. This register is a 32-bit register, and each bit is for each of the 32 FWBn registers, where bit-n of FWBVAL corresponds to FWBn. The FWBn register has to be updated if the corresponding bit in the FWBVAL register is set to 1.

To program 32 words with a single buffered Flash memory write operation, perform the following operations:

- 1. Write the 32 source data into the 32 FWBn registers.
- 2. Write the target address to the FMA register. This address must be a 32-word aligned address, which is bits [6:0] in FMA must be 0x0.
- 3. Write the Flash memory write key and the WRBUF bit to the FMC2 register. Depending on the value of the KEY bit in the BOOTCFG register, the value 0xA442 or 0x71D5 must be written into the WRKEY field for a Flash memory write to occur.
- 4. Poll the FMC2 register until the WRBUF bit is cleared or waited for the PMTS interrupt to be signaled.

Figure 6.2 shows a functional block diagram to illustrate how to write a 32-bit data into the flash memory and how to program 32-word data into the flash array using the FWBn.

![](img/29c1e26d256d271a32813b5132218e81_374_0.png)

**Figure 6.2.** Writing a 32-bit word and 32-word data into flash memory.
