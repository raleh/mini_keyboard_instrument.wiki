# **Welcome to the mini_keyboard_instrument wiki!**
## About the project

Mini keyboard instrument is arduino project from starter kit project book. It is build with momentary switches and resistors which produce different sound through piezo.

### Necessary elements for project

* four switches
* one piezo
* two kilohms resistors
* one megaohm resistor
* one of twohundred ohm resistor
_Also is needed a nine cables for connect arduino with breadboard._
1. longer red cable
2. longer black cable
3. four short red cable
4. one short black cable
5. one yellow
6. one green cable

### How to build it:
> First we need wire up breadboard with arduino with power which is 5V and ground.Then connecting the piezo, one end to the ground, another end to the pin. Switches placing in array in the middle of breadboard. The first one switch is connecting directly to power. The second, third and fourth is connecting to power through a 220-ohm, 10-kilohm and 1-megohm resistor. All the switches outputs are connecting together in one junction. The junction is connecting to the ground with 10 kilohm resistor and it's connecting to Analog In 0. Each of these acts as a voltage divider.


### The code

```
int buttons[6];
// set up an array with 6 integers
int notes[] = {262,294,330,349};

void setup() {
Serial.begin(9600);
}

void loop() {
int keyVal = analogRead(A0);
Serial.println(keyVal);
if(keyVal == 1023){
tone(8, notes[0]);
}
else if(keyVal >= 990 && keyVal <= 1010){
tone(8, notes[1]);
}
else if(keyVal >= 505 && keyVal <= 515){
tone(8, notes[2]);
}
else if(keyVal >= 5 && keyVal <= 10){
tone(8, notes[3]);
}
else{
noTone(8);
}
}
```
**Link to project:**
[mini keyboard](https://github.com/raleh/mini_keyboard_instrument)

![github logo](https://github.githubassets.com/images/modules/open_graph/github-logo.png)
