$_mod = $_GET[module];
includ( 'modules/' .$_mod . '.php' ;)
  -index.php?module=login
  -index.php?module=./login
  -index.php?module=./login.php%00
  -index.php?module=../../../etc/passwd%00