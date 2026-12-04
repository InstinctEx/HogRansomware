# Hog ransomware analysis and file recovery

I reverse-engineered a captured Windows ransomware sample to understand how it encrypted files and whether that transformation could be reversed. The project produced a C#/.NET decryptor for files encrypted by the analyzed sample.

## Recovery case study

| Question | Finding or deliverable |
| --- | --- |
| What did the analysis cover? | The sample's file-encryption behavior and the information needed to reverse it. |
| How did the analysis inform recovery? | I translated the findings into a C# Windows Forms application that handles file recovery. |
| What did the project achieve? | A working decryptor for the analyzed sample's encrypted files. Recovery scope is specific to that sample. |

## Recovery project

The [C#/.NET recovery application](HogRansomwareDecryptor/) contains the Windows Forms project and implementation. The recovery work is independent malware analysis and file recovery research.

Historical sample artifacts in this repository contain live malware. Keep review focused on the write-up and the recovery project.
