# Welcome to the ServerSettingsAPI wiki!

Here you will learn about the api and its different methods

## Required methods
You must register the api in your own plugin on enable otherwise the plugin wont work.

```php
API::register($this); // $this being your plugin instance
```

You must define a title for your form, not doing this will result in a cilent side error.
```php
API::getServerSettings()->setTitle(string $title); 
```     

## Optional methods

Icon is the icon that is displayed on the phisical button, it can either be a texture path, or a url
```php
// Icon type can be accessed from constants in the ServerSettings class
// E.G. ServerSettings::TYPE_PATH or ServerSettings::TYPE_URL
// Icon data is the actual string of the url or texture path
API::getServerSettings()->setIcon(int $iconType, string $data);
```
![image](https://user-images.githubusercontent.com/61922721/229356421-3b17709b-8424-4e5f-8902-d2ffd56c79dd.png)


Lables are just plain text for the user to read
```php                       
API::getServerSettings()->addLabel(string $text);
```
![image](https://user-images.githubusercontent.com/61922721/229355629-ef405a16-8a96-4c15-8a57-4cf21d5acc34.png)

Inputs are plaintext fields for the player to input
```php
API::getServerSettings()->addInput(string $title, string $placeholder, string $default);
```
![image](https://user-images.githubusercontent.com/61922721/229355670-2c2e24a8-9618-4827-b6cd-1927c366eb8b.png)

Toggles are on/off switches for the player to toggle
```php
API::getServerSettings()->addToggle(string $text, bool $default);
```
![image](https://user-images.githubusercontent.com/61922721/229355747-91079169-8996-40c9-9a02-af71d10bba7f.png)

Sliders are a way for the user to input integer data between to values
Step being the devision between the inputed values
```php
API::getServerSettings()->addSlider($text, int $min, int $max, int $step, int $default);
```
![image](https://user-images.githubusercontent.com/61922721/229356011-02ab911b-c328-4829-be4e-0c341550cbea.png)

Stepped sliders are a way for users to choose between multiple set values in a slider
```php
API::getServerSettings()->addStepSlider(string $text, array $options, int $defaultIndex);
```
![image](https://user-images.githubusercontent.com/61922721/229356025-2d5e68e6-bc8a-4ef0-b351-47579e6d9c1f.png)

Dropdowns are a way for players to choose between multiple set values using a list
```php
API::getServerSettings()->addDropdown(string $text, array $options, array $defaultIndex);
```
![image](https://user-images.githubusercontent.com/61922721/229356043-60539edd-a743-4071-b166-8102bb09bad5.png)

## Getting the data 
Data is presented in an array that is ordered in the order that you set every field
```php
API::getServerSettings()->addToggle(string $text, bool $default);

API::getServerSettings()->setCallable(function (Player $player, array $data = null) : void {
    if ($data == null) return;
    $value1 = $data[0]; // Would return a true false value from the toggle
});
```
