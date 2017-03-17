### [Dynamically register application](#registerApp)
The following example is lifted from DC, but the `registerApp` method can be re-used.
```php
<?php
require_once('./conf/config.inc.php');
use \utils\Persona;

// TODO: move this to the client
function registerApp($token)
{
    $url = 'http://persona/2/applications';
    $data = json_encode(array(
        'app' => 'tadc-app-development',
        'callbackUri' => 'https://tadc.vagrant/auth/login',
    ));
    $context  = stream_context_create(array(
        'http' => array(
            'header'  => array(
                'Content-type: application/json',
                "Authorization: Bearer $token",
            ),
            'method'  => 'POST',
            'content' => $data,
        )
    ));

    return file_get_contents($url, false, $context);
}

$persona = new Persona();
$tokenClient = $persona->getTokenClient();
$token = $tokenClient->obtainNewToken(
    'primate',
    'bananas',
    array('scope' => 'su')
);

$registration = registerApp($token['access_token']);
if ($registration === false) {
    exit(1);
}

define('PERSONA_APP_ID', $registration['app']);
define('PERSONA_APP_SECRET', $registration['secret']);
```