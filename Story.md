# 📘 NTU Project (NT Universal) – Behind the Scenes

NTU was the initial/code name for the project (ImMobile)

Welcome to the story behind **NTU (NT Universal)** — my attempt to create a true universal environment that works even on the earliest Windows builds and provides a desktop-like experience on limited, often abandoned hardware.

This project is powered by **C++** and **ImGui** — a combination chosen for raw performance and flexibility. I want to take you through the journey — the problems I faced, the technical trenches I fell into, and the solutions I came up with, often through sheer persistence rather than perfection.

> "I barely understand 5% of DirectX or drawing pipelines, but somehow... I built this."

---

## 🚀 The Idea Behind NTU

The motivation was simple: UWP is incredibly limiting, especially on older Windows Phone devices. Users stuck with only UWP support couldn't run advanced apps.

.NET/XAML? Way too slow, and worst of all, **completely incompatible with older builds** (14393 and below). I kept running into situations where even minor parts of XAML broke entire apps.

So I decided: let's do it differently.

- Build a strong base focused on **compatibility**.
- Make it C++-friendly.
- Let others focus on logic, while **NTU handles the heavy lifting of UI, access, and touch**.

That was the vision.

---

## 🎯 Target Platform

My focus was clear: **ARM32** for the Windows Phone community.
Could it run elsewhere? Sure. But why bother unless there's a need?

---

## 💻 On Open Source

People often ask, "Why not make the whole thing public?"
I get it — trust and transparency matter. But let’s be real:

You use dozens of closed-source apps every day. If trust is your issue, just don’t use it. Simple.

But if you're a developer or researcher, and especially if you're someone like **Omar from ImGui**, reach out. I’m happy to share.

This is a **community project**. I'm not monetizing it. I never planned to.

---

## 🙌 Credits

Big thanks to those who laid the foundation:

- **Developed by**: Bashar Astifan  
- **ImGui**: [Omar Cornut](https://github.com/ocornut)  
- **ImGui UWP**: [Ahmed Walid](https://github.com/ahmed605/imgui-uwp)

---

# 🧱 The Development Journey

Let me take you through the biggest pain points I encountered, the decisions I made, and the stuff that just wouldn’t work until it finally did.

Each section here is a chapter of what was happening *behind the scenes*.

## 📂 Storage Access

The first wall I hit? **UWP file access**. Especially for builds older than 14393. 

Microsoft allowed `HANDLE` access from 14393 onward. Anything older? You’re on your own.

So I had to write two code paths:
- One for builds **below 14393**
- Another for **14393 and up**

Some older builds wouldn’t even let me read files the user selected. I had to create weird workarounds. I had experience from a past UWP storage project, and that helped — a lot.

### File Browser

I didn’t want to use the UWP file picker, so I started with [ImFileDialog](https://github.com/dfranx/ImFileDialog). But I had to heavily modify it.

- On vertical mobile screens, the dialog looked unusable.
- Touch keyboard popped up and covered half the UI.
- Async file loading was essential to avoid freezing the UI.

I added:
- File previews
- Async loading
- Basic file operations (copy, delete, rename)

---

## ✋ Touch Handling

I thought touch would be simple. One tap = one event, right?

Nope. It was one of the hardest parts.

I had to analyze touches over **multiple frames**. Imagine this:
- One tap = maybe scroll.
- One tap + hold = maybe context menu.
- Two fingers = maybe zoom.

Delays, offsets, visibility — everything had to be accounted for. Even the angle of your finger blocking the view mattered.

Touch rules became an **entire engine of its own**.

Still not perfect, but after all the headaches, I’d say it works **70% correctly**.

---

## 🪟 The Windowing System

I wanted a desktop-style experience. That meant multiple windows, taskbars, minimize/maximize behavior.

The problems?
- Handling focus across windows was tricky.
- Mobile rotation would break layouts.
- Rendering minimized windows wasted CPU.

I built a focus manager with rules for rendering, behavior, and even **FPS throttling**:
- 30 FPS standard
- 30 FPS with CPU sleep to reduce power draw

---

## ⚙️ Configs

Yes, configs matter. I built a custom `.ini` system that automatically saves and restores settings. This made testing and UX so much easier later.

---

## 📝 Text Editor & Fields

I integrated [ImGuiColorTextEdit](https://github.com/BalazsJako/ImGuiColorTextEdit), but again — mobile broke it.

- Touch input caused weird selection bugs.
- Input pane would cover the editor.
- Needed to scroll the view when cursor was hidden.

I even supported **multiple editor instances** with their own buffers.

Zoom? Done.
Syntax colors? Extended.

A huge thanks to BalazsJako — this widget saved me.

---

## 🧩 Tabs, Scaling, and Layout

Tabs needed tap support — hover doesn’t exist on mobile.
I made a system to switch tabs on tap (technically "hovered").

DPI scaling? The usual nightmare. Every device had its own multiplier.

So I gave users custom scale controls.

---

## 🧵 Background Tasks

I didn’t plan on this... but I ended up with a **multi-queue task engine** to keep the UI smooth. It works and helps a lot with long-running operations.

---

## 📵 Forbidden Touch Zones

Mobile top/bottom screen areas are semi-dead zones (used for notifications or gestures). Touch often fails there.

I decided not to place anything critical in those spots, there are custom calculations to increase the delay of the pointer if the touch was on those places.

---

## 🎨 Styling & Menus

Style editor? Based on ImGui's demo.

Menus? They were tricky. I had to simulate click events over multiple frames to avoid unwanted behavior.

---

## 🔠 Font Madness

Mixed fonts can be a **RAM killer**. I thought adding FontAwesome would be simple.

Boom — 160MB usage.

Turns out, fonts are loaded into memory whole. I now only load the glyphs I need.

This needs a full font engine... if I ever get the time.

---

## ⚡ UWP Async Pains

Async in UWP is a mess. Half the APIs require UI thread.

No blocking, no sync alternatives. You’re stuck using `await`, `co_await`, or nothing.

Win32 doesn’t like it either.

I hacked my way through it — not proud, but it works.

---

## 🔌 API & Extensions

NTU lets you build your own **extensions**. Inspired by RetroArch/Kodi, but powered by ImGui.

I made helper APIs like:
- `ImMobileWindow`
- `ImMobileInput`
- `ImMobileImage`

They abstract away the hard stuff and let you focus on building something great.

---

## 📜 JavaScript (JSRuntime)

I value scripting. So I embedded [QuickJS](https://bellard.org/quickjs).

JavaScript lets users:
- Automate tasks
- Write simple extensions
- Skip the C++ build process

It’s fast, lightweight, and far easier to use than C++ for small tweaks.

---

## 🖼️ Image Loading & EXIF Hell

I added background image support and suddenly... **camera photos were flipped**.

Turns out: EXIF Orientation is a thing.

So I wrote logic to detect EXIF tags, rotate as needed, and cache the result.

I later found WinRT has APIs to handle this. Too late. 😅

But it works now. Even huge images are compressed + cached.

---
