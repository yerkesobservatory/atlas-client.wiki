## Controlling an Atlas telescope

If you are looking to remotely control an Atlas telescope from a Python REPL or script, then this is the section for you. `atlas-client` provides a Python `Telescope()` class that can be used to connect to the telescope and programmatically control it. To do so, you will **need an Atlas account for your telescope**. 

The connection to the telescope is created by calling `telescope = Telescope('username', 'host')`. The value of `host` is different for each telescope; note, this is the host of the Atlas server which may be different from the actual telescope server. 

All of the functions should be completely self-explanatory. An example session is presented below using most (but not all) of the available functions.  _It is important that when you are finished to call_ `telescope.disconnect()` _to allow other people to use the telescope. _


```
from telescope import Telescope

# create a telescope object - this connects to the control server
telescope = Telescope('testuser@test.com', 'telescope.host.com') 

# we can check that the connection is "aliive/working" if we want to
assert telescope.is_alive() == True

# we check that the weather is OK before we go about our tests
assert telescope.weather_ok() == True

# if not, we wait until the weather is good
telescope.wait_until_good()

# or we can just wait for X seconds
telescope.wait(60) # wait 60 seconds

# let's open the dome
telescope.open_dome()

# let's check that the dome is actually open
assert telescope.dome_open() == True

# lock the telescope
telescope.lock('testuser', 'comment')

# check that the telescope is actually open
assert telescopee.locked() == [True, 'testuser']

# check a bunch of weather stats
weather = telescope.get_weather()
weather['cloud']; weather['sun']; weather['cloud'];
weather['rain']; weather['moon']
alt = telescope.get_moon_alt()
alt = telescope.get_sun_alt()
dew = telescope.get_dew()
rain = telescope.get_rain()
cloud = telescope.get_cloud()

# we can manually enable tracking
telescope.enable_tracking()

# the current focus value of the telescope
current_focus = telescope.get_focus()
telescope.set_focus(current_focus)

# we can point using target names
target = 'M31'
alt, az = telescope.target_altaz(target)
assert telescope.target_visible(target) == True

# this pinpoints the telescope at the target
telescope.goto_target(target)

# or we can point using RA/Dec
ra = 'hh:mm:ss'; dec = 'dd:mm:ss'
alt, az = telescope.point_altaz(ra, dec)
assert telescope.point_visible(ra, dec) == True

# this pinpoints the telescope at the point
telescope.goto_point(ra, dec)

# changing filters
current_filter = telescope.current_filter()
telescope.change_filter('h-alpha')
telescope.change_filter('r-band')
telescope.change_filter('clear')

# and finally, we can take exposures, darks, biases
telescope.take_exposure('/tmp/filename_for_images', exposure_time=60,
                        count=3, binning=2, filt='r-band')
# this will result in the following files on the telescope server:
# /tmp/filename_for_images_0.fits
# /tmp/filename_for_images_1.fits
# /tmp/filename_for_images_2.fits

# or we can take darks
telescope.take_dark('/tmp/filename_for_dark', exposure_time=60, count=1
                    binning=2)
# this will result in the following file:
# /tmp/filename_for_dark_0.fits

# or we can take biases
telescope.take_bias('/tmp/filename_for_bias', count=3, binning=2)

# or we can just run arbitrary shell commands - BE SAFE (no sudo or anything)
self.run_command('echo hello world') == 'hello world'

# unlock the telescope
telescope.unlock()

# finally, let's close down!
assert telescope.close_down() == True