# Xidhu: Portfolio

Hi, I'm **Sidharth S**, also known as **Xidhu**. I'm a Software Developer at IBM India Software Labs. I work on cloud-native applications, Kubernetes and OpenShift, and DevOps pipelines. This repo has two portfolios, and the story of how I went from one to the other is below.

| Version | What it is | Link |
| --- | --- | --- |
| **v1: hand-written** | Plain HTML, CSS and JavaScript. I wrote all of it myself, with no AI. | [commit `47e4909`](https://github.com/xidhu/xidhu.github.io/tree/47e4909cc25c025a5d4bd448fdb71227f60e65e6) |
| **v2: 3D, built with AI** | An interactive 3D developer portfolio. | [xidhu.github.io](https://xidhu.github.io) · [commit `9d91cb1`](https://github.com/xidhu/xidhu.github.io/commit/9d91cb1) |

---

## v1: my first portfolio

The first version of this site is frozen in commit
[`47e4909`](https://github.com/xidhu/xidhu.github.io/tree/47e4909cc25c025a5d4bd448fdb71227f60e65e6).
To run it locally:

```bash
git checkout 47e4909cc25c025a5d4bd448fdb71227f60e65e6
# open index.html in a browser, no build step needed
```

### What was in it

It used plain HTML, CSS and vanilla JavaScript, with Bootstrap for the grid. There was no framework and no build step.

| Piece | How I built it |
| --- | --- |
| **Sections** | Home, About, Skills, Projects and Contact. I switched them by hand with `show` / `hide` classes and reveal / unreveal animations. |
| **Custom cursor** | A two-circle follower, `#follower`, that tracks `mousemove` with a small delay. |
| **Ripple effect** | A `<span>` appended on click and removed after 500 ms, on every button. |
| **Animations** | Hand-written `@keyframes` for `reveal`, `unreveal`, `pulse`, `pulse-fast`, `next` and `octocat-wave`, plus a preloader spinner. |
| **Skills** | Language percentages calculated live from my GitHub repos through the GitHub API. |
| **Projects** | Gchat, WeNow and FoodHunt, drawn from a JS array into cards. |
| **Contact** | A form with validation, custom alert popups and an email sent through SMTP. |
| **Layout** | Separate PC and mobile layouts, a drawer menu for mobile, and a side bar with social links. |

Every selector, every element and every animation in it was typed by me. No AI.

---

## The story

> I wrote all of it myself, back when I still thought in code.
> Every element, every animation, every little ripple under the cursor. I knew why each line was there,
> because I was the one who put it there.
>
> Then everything fell apart. The old stack aged, and the site stopped feeling like mine.
> So I did what the new world asks of you: I picked up AI and built the new one with it.
>
> It is faster, and it is better. It is also the part I can't ignore, because somewhere along the way
> I lost some of the ability to just sit down and think it through myself.
>
> But it's a new world with new tech, and I'm still here, still building.
> The old portfolio is where I started, and this one is where I'm headed.

---

## v2: the 3D portfolio

**Live:** [https://xidhu.github.io](https://xidhu.github.io)

The rebuild is an interactive 3D portfolio. It's built from:

- **React** for the UI.
- **three.js** with **React Three Fiber** for the 3D scene.
- **Motion** (the Framer Motion library) and **GSAP** for animation.
- **Canvas 2D** for the textures. The labels and panels in the 3D scene are drawn in code with the browser canvas API. They are not image files.
- **Web3Forms** for the contact form.

It shows the same things as v1: who I am, my skills and tools (Kubernetes, OpenShift, Docker, Terraform, Tekton, Java, Go, Python and C++), my projects, and a way to contact me. The difference is that you move through it in 3D, not by clicking between flat sections.

### Projects shown

| Project | What it is | Code |
| --- | --- | --- |
| **Gchat** | A messaging web and Android app. | [Gchat](https://github.com/xidhu/Gchat) · [gchat_app](https://github.com/xidhu/gchat_app) · [live](https://chat3-f8994.web.app) |
| **WeNow** | A weather forecasting app and API. | [App](https://github.com/xidhu/weNow-App) · [API](https://github.com/xidhu/weNow-API/) · [Android APK](https://github.com/xidhu/weNow-App/releases/download/1.0.0/WeNow-arm64-v8a-release.apk) |
| **FoodHunt** | A food ordering app. | [FoodHunt](https://github.com/xidhu/FoodHunt) |

### How the two compare

| | v1 | v2 |
| --- | --- | --- |
| Written by | Me, by hand | Me and AI |
| Stack | HTML, CSS, vanilla JS, Bootstrap | React, three.js, React Three Fiber, Motion, GSAP |
| Experience | Flat, section by section | Interactive 3D |
| Build step | None | Bundled (`assets/*.js`) |
| What I learned | How every piece works, inside out | How to direct and review work I didn't type |

---

## Find me

[GitHub](https://github.com/xidhu) · [LinkedIn](https://www.linkedin.com/in/sidharth-s-886711a8) · [Instagram](https://www.instagram.com/_.xidhu._/) · [X](https://x.com/_xidhu_) · [Email](mailto:sidhu3612@gmail.com)
