# Restoring default configuration

The following *PowerShell* commands restore the default values for the *Microsoft Defender Antivirus* definition sources, which are changed by *WiDeRedist*.

```powershell
Remove-MpPreference -SignatureFallbackOrder
Remove-MpPreference -SignatureDefinitionUpdateFileSharesSource
```
