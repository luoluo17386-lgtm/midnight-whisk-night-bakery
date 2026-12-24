# The Midnight Whisk — Night Shift Manager

![preview](preview.jpg)

Entry for the make.fun bounty **A Cat Secretly Running a Christmas
Bakery: Picture Contest**: while the humans are away, a grey manager
cat in spectacles and a green bow tie runs the midnight shift from the
counter — clipboard ("TONIGHT'S LIST") in one paw, directing three
kitten bakers with the other: one ferrying mince pies, one piping
icing onto a gingerbread house, one pulling star cookies from the
glowing oven. "OPEN LATE!", "FRESH BREAD AT MIDNIGHT" — nobody is
supposed to know.

## How it was made

- Three compositions were generated with an AI image model from
  original prompts and compared as thumbnails: an orange chef cat
  caught staring at the viewer, the chosen manager cat directing a
  kitten crew, and a black cat in a Santa hat loading a brick oven.
  The manager won on the brief's first criteria — the cat is literally
  *in charge* of a festive bakery, and the midnight signage sells the
  secret — plus originality over a stock single-chef-cat picture.
- The chosen frame was cropped slightly to enlarge the manager,
  colour-graded (saturation, contrast, gentle vignette, unsharp mask)
  and encoded as a 1024×1024 JPEG (~516 KB, under the 1 MiB cap).
- `main.py` embeds that JPEG as base64 and writes it to
  `/output/entry.png`. Standard library only; no network, no external
  files.

## Run

```sh
python3 main.py                        # writes /output/entry.png
OUTPUT_DIR=out python3 main.py         # local alternative
```

[![make.fun](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf.svg)](https://make.fun/bounty/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)
![rank](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf/luoluo17386-lgtm/midnight-whisk-night-bakery/rank.svg)
![reward](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf/luoluo17386-lgtm/midnight-whisk-night-bakery/reward.svg)
