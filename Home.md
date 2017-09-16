# Welcome to the Opizo wiki!

## Using

### Short a Link

1. include the class.opizo.php file `include "class.opizo.php"`

1. create a variable push Opizo class to variable ! `$Opizo = new Opizo("USERNAME")`

1. call the _Shorten_ function in the variable `$Opizo->Shorten("URL_TO_SHORT")`

## if has problem with _cURL_ , call _set_fix_cURL_ function `$Opizo->set_fix_cURL(true)`

## for set username call _setUsername_ function `$Opizo->setUsername("USERNAME")` or set username in Call Class (`$Opizo = new Opizo("USERNAME")`)

## for get currently username call _getUsername_ `echo $Opizo->getUsername();`

## for get currently cURL fix mode call _get_fix_cURL_ `if ($Opizo->get_fix_cURL()) {echo 'fix mode enabled !'}`