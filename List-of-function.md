### **WireHair** namespace  

***
**Enum Class and structure**  
> * <ins>**Generation error codelist**</ins>  
enum class **GenerateError** : `uint8_t`  
{ G_Success, G_CantOpenNPARFile, G_CantOpenArchiveFile, G_CantInitWirehair, G_UnknownError }  

> * <ins>**Control and repair error codelist**</ins>  
enum class **CandRError** : `uint8_t`  
{ C_CantOpenNPARFile, C_CantOpenArchiveFile, C_ArchiveIsNotSameSize, C_NeedNoRepair, C_CantCreateRepairFile, C_UnknownError, C_RepairSuccess, C_RepairFailedNotEnoughBlockToRepair }  

> * <ins>**Progression status**</ins>  
enum class **Progression** : `uint8_t`  
{ P_None, P_CreateTable, P_AnalysingFile, P_Repairing, P_Error, P_Success }  
  
> * <ins>**Structure of the parity block**</ins>  
struct **TableNPARblock**  
	std::vector<uint64_t>PacketHash Vector `with the hash of each packet`  
	uint64_t BaseOffset `Offset in parity table`  
	uint64_t BLOCKid `Id for this block`  
	uint64_t nbBlockBase `How many base block are present`  
	uint64_t nbBlockToCreate `How many block to be created based on percentage value`  
	uint64_t HashSource `Hash of the source block`  
	uint64_t HashRecovery `Hash of the recovery block`  
	uint64_t DataSize `Size of the block`  
	bool BlockCorrupted `Is the block corrupted`  
	bool needRepairing `Block need repairing (used in reparation progress independently of BlockCorrupted)`  
  
> * <ins>**Structure of the parity table**</ins>  
struct **TableNPAR**
std::vector<TableNPARblock> `Vector parity block`  
uint64_t PercentRedundancy `Percentage of redundancy`  
uint64_t kMessageBytes `Maximum size for a block`  
uint64_t kPacketSize `Size of the packet`  
uint64_t FILESize `Size of the complete file`  
   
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

> * <ins>**Control and repair if needed the file set with SetFile**</ins>  
CandRError **ControlAndRepair**()  
return **CandRError** with the control/reparation status  

> * <ins>**Retrieve the percentage of Error correction block within a NPAR file**</ins>  
uint64_t **WIREHAIR_RetrievePercentFromFile**(`std::wstring _File`)  
param **_File** NPAR file to retrieve percentage of Error correction block  
return **UINT64_T** with the percentage (Retrieve 0 if file doesn't exist or is unreadable)  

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

