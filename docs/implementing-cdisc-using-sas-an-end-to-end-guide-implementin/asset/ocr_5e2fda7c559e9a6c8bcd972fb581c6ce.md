```
<ItemRef ItemOID="DM.DMDY" OrderNumber="24" Mandatory="No" Role="Timing"
val:Core="Permissible"/>
<ItemRef ItemOID="DM.RFSTDTC" OrderNumber="25" Mandatory="No"
Role="Record Qualifier" val:Core="Expected"/>
```

Next, we want to define the label for this variable. Because it is similar to RFSTDTC, we will insert it after that:

```
<ItemDef OID="DM.RFSTDTC" Name="RFSTDTC" DataType="datetime"
def:Label="Subject Reference Start Date/Time"/>
<ItemDef OID="DM.RFXTSTDTC" Name="RFXTSTDTC" DataType="datetime"
def:Label="Date of Time of First Study Treatment Exposure"/>
```

Finally, we will add a check similar to the check for RFSTDTC. The ID for this check will come sequentially after the last check in the list (SD0096):

```
<val:Required ID="SD0087" Variable="RFSTDTC" When="@ARMCD @neig 'SCRNFAIL'
and @ARMCD @neig 'NOTASSGN", Message="RFSTDTC cannot be null for
randomized subject" Description="Subject Reference Start Date/Time
(RFSTDTC) is required for all randomized subjects, those where Planned Arm
Code (ARMCD) is not equal to 'SCRNFAIL' or 'NOTASSGN',"
Category="Consistency" Type="Warning"/>
```

```
<val:Required ID="SD0096" Variable="RFXSTDTC" When="EXSTDTC != '.'"
Message="RFXSTDTC cannot be null for subjects who received study drug"
Description="Subject First Study Drug Exposure Date/Time (RFXSTDTC) is
required for all subjects who received protocol-specified treatment or
therapy." Category="Consistency" Type="Warning"/>
```

If the task of writing your own compliance checks looks too daunting, consider communicating with OpenCDISC developers via the OpenCDISC.org web forums as a way to get additional details about how best to either create your own checks or to have the developers consider new checks for general distribution.

# Running OpenCDISC Validator in Command-Line Mode

A lesser-known feature of the OpenCDISC Validator is the ability to run it in command-line mode. In command-line mode, a third output option is available for the validation results—XML. A brief description of this functionality can be found at http://www.opencdisc.org/projects/validator/using-opencdisc-validator.

To the SAS programmer, a possibly better reason to use the tool through the command line is that it provides the ability of running it as a part of a batch process. Before demonstrating this, let's first look at how the tool can be run from the command line in a Windows environment.