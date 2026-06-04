## Sideloading

To be able to install this package, first you have to enable sideloading or developer mode

Settings → Updates & Security → For Developers → Enable Developer Mode

---

Here few details to understand what and where to use each package:

### Desktop/PC

Download the x86 version, I haven't made x64 due to no demand for it

On desktop a certificate need to be installed, 

<details>
 <summary>Steps (Click Here)</summary>
  <br>

<img width="650" alt="Idle" src="https://github.com/user-attachments/assets/9e45fa4b-4eed-4f34-bf55-7a5c6a79436b" />

</details>

---

### XBOX

No version available due to no demand for it

---

### Mobile 10

Download single package ends with `W10M`, it should be easy to install

--- 

### Mobile 8.1

The package has 1 extra file called `Dependencies` you have to install this first

then you can install the main package that ends with `WP8.1`

---

### Surface

Here you have two cases:

- Surface with 8.1 OS [Not Available]
- Surface with Windows 10

the package that ends with `surface` designed for 8.1 (not 10) and not tested 

if your surface has Windows 10, then just use `W10M` version

the package for `W10M` is universal ARM32 package (UWP) not only for W10M

but was marked like this so normal users can recognize it easily

I may re-release the 8.1 Surface version on 1.3.5 or later until it's properly tested.

---

## Links

You can find easy to download links at [ImMobile Website](http://imm.astifan.online/)

<img width="967" alt="image" src="https://github.com/user-attachments/assets/1ea8313f-4ee0-493c-9a97-57b066189155" />

---

## Tips

If you know that your device support 30FPS only, and you saw ImMobile display `FPS Drop` message too much

this because it designed to check this based on 60 FPS, unless user capped this from the settings

go to the `Render` settings at `ImMobile Settings` then disabled `Force 60 FPS` 

also enable `Limit FPS to 30`, avoid `FPS Sleep` unless you have very bad performance

<img width="487" alt="image" src="https://github.com/user-attachments/assets/53802b25-12f4-48df-aff9-d2eb746d24ee" />


Also as extra you can reduce the `DPI` scale, it can improve the speed and reduce GPU load
