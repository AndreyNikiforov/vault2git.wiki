VS 2017 gave me following,

    The type or namespace name 'VaultClientIntegrationLib' could not be found (are you missing a using directive or an assembly reference?)	Vault2GitLib Active
    
one of those general missing directive errors,

    the type of namespace could not be found (are you missing a using directive *)

To make it work with VS 2017 I had to remove following references for project `Vault2GitLib`

 - VaultClientIntegrationLib.dll
 - VaultClientNetLib.dll
 - VaultClientOperationsLib.dll
 - VaultClientUILib.dll
 - VaultLib.dll

Then, I had to add those references again.

Afterwards, I cleaned the solutions and rebuilt again.

I used Vault Client Standard 8.0.1.