# Restoring default configuration

This restores the default values for the *Windows Defender* definition sources.

```powershell
Remove-MpPreference -SignatureFallbackOrder
Remove-MpPreference -SignatureDefinitionUpdateFileSharesSource
```