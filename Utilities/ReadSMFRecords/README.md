# ReadSMFRecords
These sample scripts read System Management Facilities (SMF) records using IBM's Dependency Based Build capabilities. The script can read and process many types
of SMF records. However, only the DBB SMF record (Type:122, subType:2) is fully parsed and recorded in the report. Only the header portion of other types will be recorded in the report. See [DBB SMF support](https://www.ibm.com/docs/en/adffz/dbb/3.0.x?topic=customization-enabling-system-management-facility-smf-support) for more details.

## Configuring
The smf.properties is loaded by the read SMF script to provide default values for several parameters. Script parameters will override these values.
* hlq - High level qualifier for a working data set. The script will dump the SMF records to this data set and then read and process the records.
* recordType - The SMF record type to process. This can be a single number or a range (i.e. 0:255).
* datasets - The SMF datasets, a comma separated list, as defined in SYS1.PARMLIB(SMFPRMxx) DSNAME option. Use this when SMF records are recorded to SMF data sets. The script dumps them with IFASMFDP.
* logstreams - The SMF log streams, a comma separated list, as defined in SYS1.PARMLIB(SMFPRMxx) DEFAULTLSNAME and LSNAME options. Use this when SMF records are recorded to log streams. The script dumps them with IFASMFDL. If both logstreams and datasets are set, logstreams is used.
  * Use the SMFPRMxx member that is active on the system. It is selected by the `SMF=xx` statement in IEASYSxx (or `SMFPRM00` if none is specified). You can check the active options with the `D SMF,O` command.
  * DEFAULTLSNAME is the log stream that receives all record types not directed elsewhere. If there are no LSNAME statements, DEFAULTLSNAME is the only log stream to specify, for example `logstreams=IFASMF.VS01.DATA`.
  * If LSNAME statements exist, add those log streams to the list as well, for example `logstreams=IFASMF.VS01.DATA,IFASMF.VS01.DB2`.

Provide either datasets or logstreams. The rest of the processing is the same for both.
 
### ReadSMF.groovy
This script allows a user to read SMF records, specifically the DBB SMF record. The supported options are:
<table>
<tr>
 <td valign="top">-d,--datasets &lt;datasets&gt;</td><td valign="top">Comma separated list of SMF datasets as defined in SYS1.PARMLIB(SMFPRMxx) DSNAME option</td>
</tr>
<tr>
 <td valign="top">-e,--logEncoding &lt;encoding&gt;</td><td valign="top">Encoding of output logs. Default is UTF-8. The logs are tagged with this encoding. The HTML report is always written in UTF-8 and tagged as UTF-8</td>
</tr>
<tr>
 <td valign="top">-h,--help</td><td valign="top">help</td>
</tr>
<tr>
 <td valign="top">-l,--logstreams &lt;logstreams&gt;</td><td valign="top">Comma separated list of SMF log streams as defined in SYS1.PARMLIB(SMFPRMxx) DEFAULTLSNAME and LSNAME options, when SMF records are recorded to log streams. Takes precedence over --datasets</td>
</tr>
<tr>
 <td valign="top">-q,--hlq &lt;hlq&gt;</td><td valign="top">High level qualifier for working dataset.</td>
</tr>
<tr>
 <td valign="top">-t,--type &lt;type&gt;</td><td valign="top">SMF type to process. Can be a number or range (i.e. 0:255)</td>
</tr>
<tr>
 <td valign="top">-w,--workDir &lt;dir&gt;</td><td valign="top">Path to the output directory for the logs and the report. Default is <code>logs</code>, relative to the current directory</td>
</tr>
</table>
