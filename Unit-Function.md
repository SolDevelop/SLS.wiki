# Unit Function 
Makes Everything easy to
Make sign up and
Login system
> ——————————-——————————-
# Example Code:
> <?php
require "S&LS.php"
$UM = $_POST['Usernameinputnamehere']; $PW = $_POST['Passwordinputnamehere']; $EM = $_POST['Emailinputnamehere']; $DM = "sqlite"; $DMF = "database.db"; $TN = "the table name here";
$task = new Unit();
$task->signup($UM, $PW, $EM, $DM, $DMF, $TN);
// it returns in task->state and it // give cookie names UID
