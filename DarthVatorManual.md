# Vator manual
![alt text](images/image.png)

- The first launch is important to be made properly. It should be done at the altitude you want it to be used from. It will store that altitude in databank. Script will also remember it's position and orientation. Elevation axis will be off of a gravity well so if you start it from a slope and don't have enough thrust to compensate deviation from gravity - it is your fault.

## Is it really hard to use _not an easy setup_
### EASY SETUP
- it's a default mode in which scripts's precision is based on a user's ability to align elevator by maneuver tool. In other words I will not guarantee it's proper work in easy setup mode. That mode usually used for a quick demonstration and simple use cases. This mode can be disabled via editing __lua parameters__ from the control unit context menu.
### NOT AN EASY SETUP
- it is not hard, trust me.
- to make a proper setup you will need a customer service script which you can find in repository files.
- #### How to:
    1. put a programming board, screen and adjustor next to the place where you want your elevator to be installed
    2. adjustor should be placed rigt in the center of a cradle (elevator pad or whatever you wish to use) You can place it at any relative altitude (usually under your elevator). it will repesent the point on a future elevation axis, so that axis will be calculated from the adjustor position. Keep in mind that bc of NQ "magic" there is an offset of 0.5 to the forward and to the right of adjustor's original position. Anyway it's not crucial and you can adjust adjustor's :) position later.
    3. copy __customer_service.json__ to clipboard
    4. paste code from clipboard into the programming board via context menu
    5. link adjustor to the programming board first, then link the screen
    6. once you activate the programming board it will paste three vectors into the screen's code editor, which you can copy and paste straight into the code or (which is better) paste them to the lua parameters via context menu.
    7. via context menu of your control unit, uncheck __easy setup__ in lua parameters

## !whatever setup you choose you have to make a proper first launch!
- in both easy and not easy setup modes you have to launch it from it's base position, so it will remember correct base altitude

## CRADLE
- for the cradle you can use __sliding doors__ of any size, but ensure yourself that at least one of them is able to cover your elevator's telemeter.
- cradle example:

    ![alt text](images/cradle.png)

- doors should be connected to the relay of a cradle logic
- example of a cradle logic

    ![alt text](images/cradle_logic.png)

- there are two receivers which provide signal for a SR latch. Their channels should be set for a unique value. For that purpose we use channel "salt". Channel "salt" should be set in your elevator control's lua parameters and also used to name channels on your cradle's receivers with a pattern __dg_close_SALT/dg_open_SALT__ where SALT is your channel salt you set on elevator.

# POSSIBLE OTHER OPTIONS
---------------------------------------------------------------------------
In case you play on the same server as me.
I do provide service for the elevators, so message me once you'll be ready.
Price at your discretion with the suggested minimum of 10mq.

### RDMS
I will need rights for the elevator:
```
- build
- maneuver
- use element
- edit element
- put/retrieve/view items
```
for the core where you placed your elevator:
```
- build
- use element
- edit element
```
### Elements list
I will also need elements for the cradle (per vator):
```
space core   .... .... .... .... .... .... .... .... x1
honeycomb (enough to place a cradle skeleton)
relays  .... .... .... .... .... .... .... .... .... x5
square lights xs  .... .... .... .... .... .... .... x2
NOR operator .... .... .... .... .... .... .... .... x2
NOT operator .... .... .... .... .... .... .... .... x1
sliding doors M . .. (x4 for DVR3/4K | x9 for DVR10/3K)
receiver xs  .... .... .... .... .... .... .... .... x2
```
### Recommendations
Please note that the elevator follows a line perpendicular to the core from which it ascends.

When you place your first static core, it will be perfectly aligned with the gravity of the planet.
As you snap further cores to this first core, their perpendicular vectors will be slightly angled away from the gravity vector.
The further each core is from the first core, the larger will be the discrepancy.

Although the elevator will correct any mismatch (up to a point) the ideal situation is to place the elevator at the centre of the first core you placed in that location.
If not at the centre, then at least on that same core.

If you place the elevator on any other core, the elevator will be less precise and use more fuel.

It is also recommended that you place the elevator first, and then use that to place the space station to ensure that it too is aligned with the gravity line the elevator is using.