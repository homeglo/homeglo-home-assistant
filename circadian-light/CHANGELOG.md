## 2.1.33
- [headline] Ready for Home Assistant 2026.12.
- [small] Hue lamps with several colors stay one lamp after the update.
- [small] Devices that Home Assistant now splits in two stay in their room.

## 2.1.32
- [headline] Circadian can take over your Hue switches and sensors.
- [small] Turn off old automations right in the App.
- [small] When a smoke or gas alarm turns your lights on, they stay on.
- [small] You can restore your Hue switches, sensors and automations any time.
- [small] A Moment can now put rooms off duty.
- [small] Hue switches react faster when they have no hold set up.
- [small] The first press on a Hue switch no longer gets lost.
- [small] After a Moment that pins until Wake or Bed, lights ease back to normal over 30 minutes.
- [small] A Role above 100% no longer keeps a room's lights from changing.
- [small] A press no longer waits when you've just changed a light or room in Home Assistant.
- [small] The Curve Designer shows the sun again.

## 2.1.31
- [headline] Hue dimmers can now work the way they're labeled.
- [headline] See how bright a light is now, and why.
- [headline] Start a new home right in the App.
- [small] A light that comes on at 1% first no longer gets stuck there.
- [small] Motion no longer leaves a room dark while the App shows it on.
- [small] After Home Assistant restarts, your switches work again within seconds.
- [small] If a light misses a scheduled On and you press Off, it stays off.
- [small] When an Emergency ends, lights in a room that went off duty go back to how they were.
- [small] "Also turn off" now works only on Reach 1, and not while you're changing Reaches.
- [small] If you delete a bulb in Home Assistant, the Brain now repairs that room's Zigbee group by itself.
- [small] If you move a light to another room in Home Assistant, Circadian now asks where it belongs.
- [small] After a zone's Pin ends, Reset on the zone clears what's left over from it.
- [small] New phones can join again after your home's address changes.
- [small] With several Hue rooms, a light that misses "all on" or "all off" is put right more reliably.
- [small] Motion or a press while the Brain is starting is no longer lost.
- [small] A light you turn off right after a restart stays off.
- [small] You can add a second Reach to a new switch again.
- [small] A new Hue Smart Button turns its room on and off right away.
- [small] Four quick presses on a Hue Smart Button no longer pin the room.
- [small] Smart plugs with a child lock or indicator light can be set up now.

## 2.1.30
- [small] A light that misses a command now reliably gets its second try, also if you save a setting at that moment.
- [small] A light that comes back on duty while its room is slowly fading joins in smoothly. The other lights no longer jump.
- [small] Deleting a bulb in Home Assistant no longer keeps your other rooms from switching all their lights at once.
- [small] "Use this switch" tells you when brightness or Time Travel can't go any further.
- [small] You can change how a plug follows its room when you're away from home.

## 2.1.29
- [headline] BriteLite from anywhere
- [small] Turn BriteLite on or off in the App when you're away from home.
- [small] A Moment run right after a color or brightness change no longer says it failed.
- [small] A switch that reaches a room with no lights in it now turns the other rooms on and off correctly.
- [small] Undo no longer turns off a fan that was running.

## 2.1.28
- [headline] Sensors follow the room's timer
- [small] In a room with a room timer, a sensor uses that time or a shorter one you pick. It can no longer leave the lights on for good.
- [headline] Your switches, live in the App
- [small] Try a switch's buttons from your phone.
- [small] Change where a switch acts and it works right away.
- [small] A lamp or plug that shares a device with a switch moves to the new room with it.
- [small] Reset on a section's switch also restarts the room's timer.
- [small] History shows when the weather changed your light.
- [small] Pin length works again, for BriteLite from a switch too.

## 2.1.27
- [headline] New switches and sensors you add in Home Assistant show up in Controls again, ready to set up.

## 2.1.26
- [headline] Decorations: a stronger countdown in dim homes
- [small] Before Gather, the two blinks are quicker.
- [small] In a dim home, the blinks and countdown beats now go bright enough to see.
- [small] Dabble and Afterglow share color evenly between bulbs, so a small room no longer gets more than its share.

## 2.1.25
- [headline] Decorations: a better show
- [small] The lights dip and rise twice, slowly, before the Gather, so everyone knows it's coming.
- [small] Confetti changes in up to five groups of color and white lights.
- [small] Confetti winds down over 30 seconds. In Afterglow, lights take turns in color while the rest keep your usual light.
- [small] Base keepers join the Gather, countdown, flash and Confetti.
- [small] A room that goes off duty no longer interrupts the countdown.
- [headline] Dim a room in the evening and it stays dim
- [small] Your brightness holds until the day's light comes down to meet it, instead of drifting back up. Brightening in the morning works the same way.
- [small] When your brightness stays, the color still follows the time of day. A restart no longer loses it.
- [headline] Plugs belong to a section, like lights
- [small] A plug goes on and off with its section. A fan can have a section of its own and keep running when the room's timer ends.
- [small] A fan or other plug that isn't a lamp never makes a room count as on.
- [small] Connections shows devices that need attention: missing, low on battery or not responding.
- [small] Rooms you haven't set up yet show in the App.
- [small] The Brain keeps a record of why it changed a light, and more detail when it notices a problem. It stays in your home unless you send it.

## 2.1.24
- [headline] Decorations: move back and forward through the show, and let the countdown start by itself
- [small] A Decoration comes back after a restart, and a countdown that was due still lands on time.
- [small] Dabble works in each room, with your own fade, hold and pace. Afterglow can turn a light white now and then.
- [small] The countdown keeps its 1-second beat when some lights aren't responding.
- [headline] A switch for one section can now change the whole room's light
- [small] Time Travel and Glos on a section's switch move the whole room.
- [small] Turning on a section always gives light, even when its layer is off at that time. It starts very dim, and Brighter works from there.
- [small] A section with one layer follows that layer, even when you turn it on with its own switch. Some sections may look dimmer.
- [small] Turning a room on, or picking a Glo, starts the Room timer from the App and from a Moment too. Motion in any lit section keeps the whole room on.
- [small] A room no longer dims to half while you're in it.
- [small] Zone Reset no longer changes a room's timer.
- [small] Room names match Home Assistant's capital letters.
- [small] New lights you add in Home Assistant show under Finish setup on Home again.
- [small] Motion and contact sensors show when they were last used.
- [small] Diagnostic reports no longer list recent light changes.

## 2.1.23
- [headline] Decorations: new Dabble effect. Between peaks, one light here and there slowly turns a deep color and back, as bright as the lights around it.
- [small] Decorations: set a countdown time and the lights gather on their own a few minutes before, with two slow blinks to call everyone in. The countdown lands right on the time.
- [small] Decorations: skip ahead to Afterglow during Confetti, or skip Afterglow to go back to Sparkle.
- [small] A switch press that crosses a background light update no longer leaves a light off for up to 10 seconds.
- [small] A Section set with its own switch now gets the same color temperature adjustment as the rest of the Room, so it no longer looks dimmer at warm colors. Reset also restores a Section's own timer to the Room's.
- [small] Brightness sliders know where your lights are already at their brightest at warm colors.

## 2.1.22
- [small] Lights that turn on in two steps no longer wait on a light that is slow to answer, so a whole Room finishes in about a second.
- [small] Decorations: brightening or dimming a Room with its switch now works during a Decoration. Sparkle follows right away; changes made during the show wait for Afterglow or the end. Reset returns the Room to the Decoration's light.
- [small] Owners can rename a phone and see when each phone was last used, and anyone can forget their own phone.

## 2.1.21
- [small] Owners can add people and phones from Settings › Users again, at home on Wi-Fi or while they're away. Check their four digits before you let them in.
- [small] History shows which Sections stayed off when a Room turned on, in the event details.
- [small] The sun sheet shows today's sky again, and the day graph shows where sun dimming lowers your light.
- [small] Connections shows whether your Home Assistant is connected.
- [small] Decorations: Sparkle can twinkle in colors with slow fades, and Afterglow is brighter, with colors balanced and warm whites mixed in.

## 2.1.20
- [small] History shows which Sections stayed off when a Room turned on, in the event details.
- [small] The sun sheet shows today's sky again, and the day graph shows where sun dimming lowers your light.
- [small] Owners can add people and phones from Settings › Users again on Home Assistant homes.

## 2.1.19
- [small] Afterglow starts changing colour the moment Confetti ends, and Sparkle returns after 30 seconds instead of a minute.
- [small] Twinkles in Afterglow start from each light's current brightness.
- [small] Sparkle twinkles look about the same size in dim and bright Rooms.

## 2.1.18
- [small] Base keepers dim with the Room for the Countdown, join the Flash at full brightness, then return to their normal light for Confetti and Afterglow.
- [small] Sparkle changes you save during a Decoration take effect right away.
- [small] You can change base keepers while Sparkle is running.
- [small] The Countdown keeps its one-second beat even when a light is slow to answer.
- [small] A Decoration keeps its Countdown and Flash when a few lights are not yet in its group, and the Brain adds them as soon as they answer.
- [small] Violet twinkles in Midnight Gold change colour more smoothly, without the extra brightness.
- [small] The Decoration's Gather keeps your lights' colour and only dims them.

## 2.1.17
- [small] The Decoration Countdown keeps beating to the end, even when a light stops answering for a moment.
- [small] At the end of the Countdown, all Decoration lights flash together as one.
- [small] The Flash and Confetti are at full brightness.
- [small] Sparkle rests during Confetti, so the colours stay full.
- [small] During a Decoration, other lights on the same network wait to adjust until Confetti ends. Switches, motion and the App still work at once.
- [small] Lights that come back during the Flash join the others.
- [small] Hue lights connected through Home Assistant get the same quick second try as other lights when a Room command is missed.

## 2.1.16
- [small] You can start Emergency from a switch, even when the lights are busy.
- [small] During Emergency, the Brain keeps trying lights that missed the first signal.
- [small] When Emergency ends, lights that missed the change get another chance to return to their previous settings.
- [small] Reset a Zone from a switch to end a Decoration.
- [small] Lights blink again to confirm a switch press, then return to the brightness and color you saw before.
- [small] When lights in a Room switch on one at a time, they can reach the set brightness about half a second sooner.
- [small] Turning a Room off during a Decoration now turns it off and keeps it dark. Turning it on brings it back in the Decoration's light.
- [small] When you turn a Room on during a Decoration, its lights come on faster.
- [small] A Room you turn on during the Countdown joins the other Rooms in the same light. If you turn it on just as the Flash is due, it joins half a second after the Flash.
- [small] If you change a Room after Emergency ends, the Brain remembers your change even after a restart.
- [small] Moving a light to another Room now works for every light. Lights that share one device move together.
- [small] Moving a plug to another Room now works for every plug. Outlets that share one device move together.

## 2.1.15
- [small] Lights you’ve already saved stop showing up as New. Newly placed lights stay marked New until you confirm them or the reminder expires.
- [small] Long fades send fewer updates, especially when several Rooms are fading at once.
- [small] When a light group is busy, the Brain gives it time to catch up before trying again.
- [small] A press can get through sooner while the Brain is still waiting for a previous lighting update.
- [small] Support reports show when the Brain sent recent light and switch commands and how long the replies took.
- [small] Set how often each Room sparkles and how much brighter each sparkle gets.
- [small] Champagne sparkles have a soft gold tint. Choose Brightness only to keep each light’s color.
- [small] Choose a 3-second countdown or skip straight from Gather to Flash.
- [small] Homes set up for a faster countdown can pulse once a second.

## 2.1.14
- [small] On Home Assistant homes, the weather once again helps set daytime brightness.
- [small] Lights no longer jump brighter when a sensor Boost or timer ends during a fade.
- [small] Hue lights respond more reliably to a press just after Emergency ends or a Party changes the lights.
- [small] When you choose a light for switch feedback, you can see which groups are unavailable.
- [small] With automatic confirmation on, working lights in a Room stop showing as new after the time you set.

## 2.1.13
- [small] After the Brain restarts, every Room comes back the way the Brain had it.
- [small] A Party that starts while Rooms are changing picks up the right Rooms.
- [small] If saved Room settings are lost, the Brain restores them from its last copy and tells you.
- [small] After a power cut, lights always come back as they were.
- [small] Move a smart plug to another Room in the App.
- [small] A switch or App press right after an automatic change goes out faster.
- [small] A sensor can now Boost just one Section of a Room, like a closet or cabinet.

## 2.1.12
- [small] Switches flash again when a press can't be done, and for Reach and Pin.
- [small] A light that stops responding is noticed sooner and left alone until it's back.
- [small] After a power cut, lights come back at the right brightness.
- [small] A Room whose light group is partly broken still gets its updates.
- [small] Motion works again right after the Brain restarts.
- [small] After the Brain restarts, a light turned on outside the Brain in an Off Room goes back off.
- [small] Off right after a Party ends is instant again.
- [small] Rooms that were Off before a Party go back Off when it ends.
- [small] Aurora behaves as it did before.
- [small] Off is instant even when Home Assistant is slow to answer.
- [small] Turning lights on from a switch or the App uses the usual fade-up from dim.
- [small] Brightness and Time Travel changes in the App glide over half a second again.
- [small] Changing a Room's settings in the App shows on its lights at once.
- [small] Switch and sensor names and areas sync to Home Assistant again.
- [small] A lamp that missed a step is put right within a second.
- [small] Off-duty Rooms are left alone at start-up.
- [small] Off is instant even while an earlier command is still being answered.
- [small] Rooms picked for a Party turn on when it starts, even if they were Off.

## 2.1.11
- [small] Add, rename, reorder and remove Rooms and Zones from the App.
- [small] Brightness, Time Travel and Pin changes keep a Room's switch or motion timer going.
- [small] Back on duty picks up lights you turned on another way.
- [small] Lights changed outside Circadian are put back within seconds.
- [small] A light that comes back after losing power catches up straight away.
- [small] A light you turn off no longer comes back on by itself a few seconds later.
- [small] Hue Sync: lights in a movie or game session go off duty, then come back when it ends.
- [small] Party: turning on a Room during a Party brings it into the Party.
- [small] Party: brightness and Glo changes in a Party Room show straight away.
- [small] Party can end by returning lights to your Circadian curve.
- [small] Light groups repair themselves when Rooms change.
- [small] Fewer repeat commands to your lights.

## 2.1.10
- [small] Room presses are faster: the Brain uses your light groups again.
- [small] Room brightness no longer goes blank after the Brain finds a light.
- [small] Party: white-only lights join in warm or cool white.
- [small] Find lights that aren't in a Room yet: Identify flashes them.
- [small] Renaming a light can also rename it in Home Assistant (optional).
- [small] Motion sensors: set sensitivity, test a sensor, and undo the test.
- [small] Smart plugs: switch them from the App and choose how each starts.
- [small] Add a Third Reality contact sensor to a Room.
- [small] Change your Rooms from the App: merge, make Sections, or remove.
- [small] After a power cut, lights come back the way they were.
- [small] BriteLite works from your switches.

## 2.1.9
- [small] Party: start, end and countdown answer faster, and lights always return to normal when it ends.
- [small] Party: choose palettes, the beat and which Rooms join; accent lights join in their own dim colours.
- [small] Find a light: tap Identify and it flashes so you can spot it.
- [small] Rename lights from the App.
- [small] Edit your Layers from the App.
- [small] Set the sky (cloudy, pouring, clear) for today when the weather reading is off.
- [small] Help can send a privacy-safe Brain report to HomeGlo support.
- [small] Sync refreshes your light groups and tells you if a Room has a problem.
- [small] Settings shows how many invites are waiting.

## 2.1.7
- [small] Room schedules turn lights on and off again, including at sunrise and sunset.
- [small] Motion works again with sensors that report both motion and occupancy.
- [small] The App shows when Emergency is on while the Brain reconnects to Home Assistant.

## 2.1.6
- [small] You can create, edit and run Moments in the App again, including starting a Party.
- [small] Open a Room and tap Lights to see its lights again.
- [small] Pin, timed Off duty and color controls are back in the App.

## 2.1.5
- [small] Party's Sparkle now moves smoothly from light to light, instead of leaving some lights stuck.
- [small] You can move lights between Rooms again (needs the latest App).
- [small] Turning a Room off or on now includes its Sections, and Sections show in the App again.

## 2.1.4
- [small] The App updates by itself when something changes, so you don't need to refresh.
- [small] Room cards show a Glo or Time Travel change within about a second.
- [small] Home Assistant homes get back Room NiteLite and BriteLite, and the Wake and Bed marks on the Time slider.
- [small] Owners can turn Party on or off in Light Lab while at home. The Brain restarts briefly to apply it.
- [small] Rooms added during a Party go back to normal when it ends.
- [small] Updates restart the Brain faster.

## 2.1.3
- [small] Party shows start on Home Assistant homes.
- [small] History works on Home Assistant homes.

## 2.1.2
- [small] Phones connect again on Home Assistant homes.

## 2.1.1
- [small] Settings and switch changes save again on Home Assistant homes.

## 2.1.0
- [headline] Party: pick Rooms and your lights split into colour groups for a show.
- [small] Same lights, switches and schedules, now on HomeGlo's new Brain engine.

## 2.0.12

### Highlights
- When Hue lights get two quick changes, Circadian can repeat the last one to help it stick.
- You can move switches between Rooms. To put one in a Section, set What's plugged in to A light first.

### Release details
- Run a Moment from a switch and each Room it leaves lit uses its own shutoff timer, unless the Moment sets one.
- During Emergency, tapping Reset on any Zone in the app ends Emergency throughout your home. Tap again to reset the Zone.
- Support reports now show how often Circadian sends or skips a Hue retry.

## 2.0.11
### Highlights
- New glo choices, ready for the new App screens.
### Release details
- Picking a glo clears that room's pin.
- Lights stay on while motion still sees you.
- Hue switches respond faster.

## 2.0.10

### Highlights

- When you tap a glo or Time Travel ahead, the room stays at that moment until the day catches up.
- With App 1.1.1 or later, your Home and Room pages switch to the new Time Travel design.
- Settings › Connections › Brain now checks for a new Brain update as soon as you open it.

## 2.0.9

### Highlights

- The App stays up to date while Home Assistant restarts.
- Now named HomeGlo Brain in Home Assistant.

## 2.0.8

### Highlights

- Move between update rings from the App.

## 2.0.7

### Release details

- The Home Assistant panel carries HomeGlo App 1.1.0 (build 85).
- This test-ring Lab candidate includes the signed glo ladder and accepted responsiveness Slice 1.
- Paid-plan receipts remain off.

## 2.0.5

### Highlights

- [small] Rooms held Off during Party now stay Off after the Brain restarts.
- [small] Improved control of plugs used for lamps.
- [small] Improved responsiveness while preparing Support reports.

### Release details

- The Home Assistant panel carries HomeGlo App 1.1.0 (build 85).
- Paid-plan receipts remain off; paid feature gates remain open.

## 2.0.1

### Highlights

- [headline] Lights you move to another Room in Home Assistant can come back under To set up so you can check them. Working lights confirm by themselves after two days.
- [small] Pins you set now also hold sun dimming and daylight color steady.
- [small] New glo Pins end when your curve reaches their chosen moment.
- [small] Room names you set in the App now stay on Home even when the Home Assistant Area has a different name.
- [small] A light already in Devices no longer also shows as available to add.
- [small] Room adjustments under a Zone Pin now fade back to the Zone's Pin without leaving an extra Room Pin.
- [small] Rooms following a Zone Pin now return smoothly when it ends.
- [small] New Homes no longer add the built-in Evening Layer through Manage lights; existing Layers stay.
- [small] Brightness readouts now follow warm-color fade limits and Section timer warnings.
- [small] The Home Assistant add-on and sidebar are now named Circadian Light Brain.

### Release details

- The Home Assistant panel carries HomeGlo App 1.1.0 (build 65).

## 2.0.0

### Highlights
- [headline] Use your lights from anywhere
- [small] Lights on gently from a hold
- [small] Choose what a tap does when lights are off
- [small] Emergency shows its progress and fades back in 4 seconds
- [small] Sun dimming now always runs at full strength
- [small] Support reports no longer slow your switches
- [small] Fixed a brief flash of color after a reconnect

## 1.4.98

### Highlights
- [headline] Use the App away from home.
- [headline] Remove a lost phone.
- [headline] Lights come back as they were after a power cut.
- [small] Choose Sections that don't turn on with their Room.
- [small] A Room's motion timer or door now turns off the whole Room, Sections included.
- [small] Motion fixes, and Zone Reset fixes.
- [small] Identify now lights a bulb that's off.
- [small] Lights that come back after losing power are corrected right away.
- [small] Finish setup can start a smart plug.
- [small] The support report now includes the health of your switches and sensors.
- [small] Manage Lights shows started relays and hides group devices.
- [small] The Home Assistant panel matches the latest App.

## 1.4.96

### Highlights
- [small] Fixed a connection error when opening Circadian Light from the Home Assistant sidebar.

## 1.4.95

### Highlights
- [headline] The Circadian Light sidebar in Home Assistant now opens the app.

## 1.4.93

### Highlights
- [small] Pressing Reset, on a switch or in the app, now also cancels a Room's turn-off countdown, so the lights stay on. A switch with its own countdown starts that one instead.

## 1.4.92

### Highlights
- [small] Pressing Reset, on a switch or in the app, now also cancels a Room's turn-off countdown, so the lights stay on. A switch with its own countdown starts that one instead.

## 1.4.91

### Highlights
- [headline] Motion turns lights on much faster in some scenarios.
- [small] If the Brain ever loses its saved Rooms, it puts them back from its own copy and tells you in the Circadian Light app.
- [small] Emergency turns every light on together, and keeps retrying any light that didn't answer.
- [small] Motion, and your own taps, try again by themselves if the lights changed underneath them.
- [small] Holding a switch keeps working when lights are added to or removed from a Room.
- [small] Moments show which switch button uses them.

- Hue lights can turn on without waiting for the Zigbee fade in a mixed Room.
- Emergency Start uses confirmed light groups. Follow-up checks reach lights that missed the first pass or came back online during Emergency.
- Eligible motion, switch and App commands can retry when the light map changes before a send.
- Switch holds keep working through light-map updates when the Room still contains the same lights.
- Recover missing Room and Zone memory from a saved copy and show a notice in the App.
- Moment usage shows the switch button that runs the Moment.

## 1.4.90

### Highlights

- [headline] Emergency now ends gently: every Room fades back to its normal light over 10 seconds.
- [headline] The Circadian Light app now opens right inside Home Assistant's sidebar.
- [small] Emergency turns lights on with a quick fade instead of a jump.
- [small] Faster reconnecting when your home's network address changes.
- [small] History now shows what motion sensors did.
- [small] The Brain is now a compiled build.

- Emergency End fades lights back over ten seconds. Emergency Start uses the normal turn-on fade, capped at one second.
- Open the HomeGlo panel inside Home Assistant to manage Zone order and edit Layers.
- Use the compiled Brain on 64-bit ARM and x86 add-on images.

## 1.4.89

- Brightness and Time Travel use the same Home-wide step size across Zones. If saved Zone counts disagree and the Home has no saved count, the ruler uses 10 steps. Your saved Zone counts stay in place.
- Time Travel finds the next visible change faster when several Rooms are already at full brightness.
- Your existing Hue dimmer button mappings stay in place when you update.
- Emergency ends when you release the last Room still held in Emergency.

### Highlights

- [small] Fixes lights that could stay stuck after a late On or a scene change.
- [small] Time Travel responds faster in large homes.
- [small] Brightness steps feel the same in every Zone, even ones with a narrow range (after an App update).
- [small] Emergency mode ends by itself once every Room is back to normal (after an App update).
- [small] New homes get a simpler Hue dimmer button layout.
- [small] The App tells you when a Brain update is ready (after an App update).

## 1.4.88

- Emergency now covers the whole home: one hold turns every Room on full bright, and End returns each Room to what it was doing.
- Switch presses no longer wait behind background saves.
- Presses right after a restart work sooner; until Home Assistant confirms a light group, lights are sent one by one.
- Time Travel and brightness taps move to the next change you can see. Time Travel keeps working in a pinned Room that is off or has only on/off lights.
- Set how clear or cloudy the sky is from the App, for 1, 2 or 4 hours or until tomorrow.
- The sun's full-strength level is now 40% for everyone.
- The App shows which Rooms and controls still need setting up, and why a sensor can't act.
- Installs check that Rooms, Zones, schedules, Moments and controls come through an update unchanged.

### Highlights

- [small] Every Time Travel and Brightness tap now makes a change you can see.
- [headline] Set how clear or cloudy the sky is from the App.
- [small] See which Rooms and controls still need setup, and why.
- [small] Updates keep your Rooms, Zones, schedules, Moments and switches.

## 1.4.86

- Keep Brain data in the add-on's own configuration directory, with verified migration from the previous location and clearer recovery warnings.
- Show supported power-recovery settings and recent Zigbee signal facts in device details. Place a No-Room light into a Room, or Identify it independently.
- Lights with no usable name show a tidy name built from their id.
- Re-check a Zigbee bulb's power-on setting when it comes back.
- Preserve an accepted Contact-close Off through a registry gap, while respecting reopened doors and current Room membership.
- Let periodic group updates serve healthy lights while a busy bulb keeps its own recovery work.
- Follow Home Assistant registry changes automatically when Room light membership changes, preserving Section and Layer settings.
- Expose the Room switch Off-after setting, show ordered Control setup reasons, and use five seconds as the default teaching-note window.
- Let negative Balance reduce brightness below the curve minimum, including NiteLite and Pins, while preserving hard light limits.
- Record Activity through a background store and keep related Home, Room, Section and Control views consistent.
- Change the Return pace without jumping the current adjustment. Reset ignores tiny residual adjustments and preserves active Pins.

## 1.4.85

- Keep ordered Manage lights edits atomic and check every operation against a pending Room move.
- Keep admitted Contact-close Off actions through intervening actions, while respecting other open doors and the current Reach.
- Seed Inside and Outside on fresh Homes, report Rooms that have not started, and support switch-level Also off plus bulk Control duty changes.
- Follow current Control names and return the saved Controls basis with Undo replies.
- Report coherent Room, Section and Main fade brightness samples and landing targets.
- Offer Room Glo up only when that Room has its own adjustment or Pin.
- Supply the Home's upcoming and recent timezone offset changes and save the Sun-exposure journey flag independently of the Balance journey flag.
- Retain the accepted startup logging and architecture recipe improvements. Image and target qualification remain separate release gates.

## 1.4.84

- Restored the 1.4.83 image recipe. Home Assistant's standard multi-architecture YAML recipe and local amd64 builds are deferred to Brain185, using Supervisor-compatible tag pins and a post-build base-digest check.
- Lights returning after a power cut receive their current intended settings. Returning lights in the same Room share the recovery calculation.
- Brightness calculations keep their precision until the final whole-percent light level. Room Full follows the Room's Standard lights while preserving separate Section adjustments.
- Time Travel preserves stamped Room and Zone Color adjustments, including long Pins that cross a restart boundary.
- Section NiteLite and BriteLite use the Room preset when the rest of that Room is off, leaving only the selected Sections on.
- Hue Hub switches follow the revised tap and burst rules, with repeated brightness and Color steps and bounded recovery for an unmatched release. Eligible Zigbee single actions can run without waiting for their trailing summary.
- Pin previews and feedback choose eligible lit lights in the first lit Room in the Reach.
- The App can show when a whole-Room fade is due to finish. This reports the Room's fade clock.
- Settings reads yield between bounded pieces of work. A frozen Brain event loop can exit for an in-place service restart, with a repeated-exit guard.

## 1.4.83

- Fixed missed presses and false double presses from switches paired through a Hue Hub.
- Hue Hub lights that miss an Off are now corrected within a few seconds, not about 20.
- Changing a Room or Section ends that Room's fade, whether it is fading on or off. Zone changes and Quick Wake or Bedtime let Room fades continue. A press that changes nothing never ends a fade.
- Fixed Time Travel reporting "No change" too soon during a fade.
- Dimmer can go down to 1%, even when the Zone's curve minimum is higher. Time Travel and NiteLite still follow the curve.
- Quick Wake and Quick Bedtime now Pin the Zone until Wake or Bedtime, instead of Pinning each Room.
- Time Travel on a Section switch now moves the whole Room when the rest of that Room is off. Otherwise the switch shows "can't do that".
- Switch cues: the Reach-number blink and "can't do that" use the switch's cue light (Automatic picks from its first Reach). Pin and hold cues blink inside the current Reach. Rooms no longer have their own cue light setting.
- Identify flashes the chosen light strongly for about five seconds. Tap again to stop, or choose another light.
- Off-duty switches and sensors still show when they were last used, without changing any lights.
- Motion and contact Reaches that were switched off or set to "Do nothing" are removed. A sensor left with none goes off duty.
- Changes to the Home Assistant add-on options now take effect on restart.
- Older Reaches can be opened and edited on the same Reach page.
- The Controls list loads faster.
- Adding a new or found Room to a Zone leaves it off duty until you turn it on duty.
