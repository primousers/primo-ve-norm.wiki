1. According to [ExLibris documentation](https://knowledge.exlibrisgroup.com/Primo/Product_Documentation/020Primo_VE/Primo_VE_(English)/100Loading_Records_from_External_Sources_into_Primo_VE/Configuring_Normalization_Rules_for_External_Resources_(Primo_VE)#Actions)
> Due to a Java dependency, we support only functions provided with XPATH version 1.0

2. Regex queries are limited because [only the following escape sequences are supported](https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/Metadata_Management/016Working_with_Rules/020Working_with_Normalization_Rules#Normalization_Rules_for_Dublin_Core_Records):
> \b \t \n \f \r \" \' \\

There is now an [Ideas Exchange proposal](https://ideas.exlibrisgroup.com/forums/308176-primo/suggestions/46872118-enhance-dc-xml-normalization-routines-for-external) asking Ex Libris to implement full regex and/or XPath / XQuery functionality to enable more complex XML rules to be developed.
