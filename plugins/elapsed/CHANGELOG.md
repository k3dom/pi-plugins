# @pi-plugins/elapsed

## 0.2.7

### Patch Changes

- 5fd84b6: Bundle Effect 4.2.2 instead of 4.2.1 and build against pi 1.12.0.

## 0.2.6

### Patch Changes

- 505c2a5: Bundle Effect 4.2.1 instead of 4.2.0 and build against pi 1.10.0.

## 0.2.5

### Patch Changes

- 83cab34: Bundle Effect 4.2.0 instead of 4.1.7 and build against pi 1.8.0.
- a348075: Include `CHANGELOG.md` in the npm package, so pi shows what changed after an
  update.

## 0.2.4

### Patch Changes

- 9ab3f59: Bundle Effect 4.1.7 instead of 4.1.5 and build against pi 1.7.0.

## 0.2.3

### Patch Changes

- 16e8941: Bundle Effect 4.1.5 instead of 4.1.4 and build against pi 1.6.0.

## 0.2.2

### Patch Changes

- b481122: Bundle Effect 4.1.4 instead of 4.1.2 and build against pi 1.5.2.

## 0.2.1

### Patch Changes

- bf3a5c3: Bundle Effect 4.1.2 instead of 4.0.0-rc.115 and build against pi 1.5.0.

## 0.2.0

### Minor Changes

- eed091c: Hide pi's animated spinner and let the timer show that pi is working. The spinner
  redraws the whole screen every 80 ms, which in fullscreen mode re-measures the
  entire transcript and takes a third to half of a CPU core in long sessions. With
  the timer alone, pi redraws once a second.

## 0.1.2

### Patch Changes

- a72464e: Restructure the internals around Effect services, schema-decoded data and Effect's
  data modules. Behaviour is unchanged.

## 0.1.1

### Patch Changes

- cb59f15: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.103 and Pi 0.83.0 compatibility updates.
