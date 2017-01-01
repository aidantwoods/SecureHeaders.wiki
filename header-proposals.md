When a header proposal is made, a header with name *header_name* will be added so long as the following conditions are met:

* *header_name* has not been [staged for removal](remove_header)
* *header_name* has not already been set

If both these conditions are met, the header with name *header_name* will be added. Otherwise the header proposal will fail, and no action will be taken.