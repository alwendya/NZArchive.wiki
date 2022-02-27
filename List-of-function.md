### **WireHair** namespace  

***
**Enum Class**  
> * <ins>**Generation error codelist**</ins>  
enum class **GenerateError** : `uint8_t`  
{ G_Success, G_CantOpenNPARFile, G_CantOpenArchiveFile, G_CantInitWirehair, G_UnknownError }  

> * <ins>**Control and repair error codelist**</ins>  
enum class **CandRError** : `uint8_t`  
{ C_CantOpenNPARFile, C_CantOpenArchiveFile, C_ArchiveIsNotSameSize, C_NeedNoRepair, C_CantCreateRepairFile, C_UnknownError, C_RepairSuccess, C_RepairFailedNotEnoughBlockToRepair }  

> * <ins>**Progression status**</ins>  
enum class **Progression** : `uint8_t`  
{ P_None, P_CreateTable, P_AnalysingFile, P_Repairing, P_Error, P_Success }  
  
  
**Function**  
> * <ins>**Set path of NPAR file and archive file**</ins>  
void **SetPATH**(`std::wstring FileToProceed`, `std::wstring FileNPAR`)  
param	**FileToProceed** Full path of the file to proceed  
param	**FileNPAR** Length of the random wstring sequence  
return **None**  

> * <ins>**Generate a given percentage of recovery block for the source file**</ins>  
GenerateError **GenerateNPARfile**(`int PercentRedundancy`)  
param	**PercentRedundancy**	Percentage of recovery block to generate basing of the source file  
return	**GenerateError** with the generation status  

> * <ins>**Return the progression of the generation operation**</ins>  
double **GenerateProgress**(`Progression& _CreateType`)  
param	**_CreateType** (OUT) Retrieve the operation step  
return	**DOUBLE** with the progresion value  

> * <ins>**Return the progression of the Control/repairing operation**</ins>  
double **ControlAndRepairProgress**(`Progression& ProgType`)  
param	**ProgType** (OUT) Retrieve the operation step  
return	**DOUBLE** with the progresion value  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

