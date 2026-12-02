---
marp: true
size: 16:9
theme: default
paginate: true
html: true
header: '**Will our computers keep getting faster?**'
---

<style>
section {
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
  background: #fcfcfa;
  color: #1c1c1a;
  font-size: 28px;
  line-height: 1.4;
  padding: 64px 76px 72px;
  letter-spacing: -0.002em;
}
header {
  color: #a3a39c;
  font-size: 0.4em;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}
footer {
  color: #adada6;
  font-size: 0.38em;
  letter-spacing: 0.08em;
}
h1 {
  font-size: 1.95em;
  line-height: 1.1;
  font-weight: 700;
  color: #14140f;
  margin: 0 0 0.55em;
  letter-spacing: -0.02em;
}
h2 {
  font-size: 0.46em;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.24em;
  color: #8a8a82;
  margin: 0 0 1.1em;
}
h2::before {
  content: "";
  display: inline-block;
  width: 0.9em;
  height: 2px;
  margin-right: 0.75em;
  vertical-align: middle;
  background: #2a5d7c;
}
strong { color: #24506b; font-weight: 700; }
em { color: #55554f; font-style: italic; }
ul { margin: 0.3em 0 0; padding-left: 0; list-style: none; }
li {
  position: relative;
  padding-left: 1.2em;
  margin: 0.5em 0;
  line-height: 1.38;
}
li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0.55em;
  width: 0.4em;
  height: 1px;
  background: #9a9a92;
}
section.lead { text-align: left; justify-content: center; }
section.lead h1 { font-size: 2.45em; max-width: 18ch; }
section.lead .rule { width: 88px; height: 2px; background: #2a5d7c; margin: 30px 0 26px; }
section.lead p { color: #7d7d76; font-size: 0.68em; margin: 0; letter-spacing: 0.01em; }
section.statement { justify-content: center; text-align: center; }
section.statement h1 { font-size: 2.6em; margin: 0 auto; max-width: 22ch; }
section.statement p { color: #7d7d76; font-size: 0.62em; margin: 1em auto 0; max-width: 30ch; }

/* Text/image pairs: keep the copy clear of the background image */
section.media { padding-right: 48%; }
section.media h1 { font-size: 1.7em; }
section.media li { font-size: 0.94em; }

/* Two-up image grids */
.film, .duo {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
  margin: 0 0 18px;
}
figure { margin: 0; }
.film img, .duo img { display: block; width: 100%; border-radius: 2px; }
.film img { height: 330px; object-fit: cover; }
.duo img { height: 260px; object-fit: contain; background: #ffffff; border: 1px solid #ececE6; }
figcaption {
  margin-top: 10px;
  font-size: 0.42em;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #8a8a82;
}
.credit {
  display: block;
  margin-top: 1.4em;
  font-size: 0.28em;
  color: #b8b8b1;
  letter-spacing: 0.03em;
}
.note { font-size: 0.62em; color: #7d7d76; margin-top: 0.6em; }
.banner { display: block; width: 96%; margin: 0.05em 0 0.7em; }
section::after {
  color: #9a9a92;
  background: rgba(252, 252, 250, 0.82);
  padding: 0.06em 0.5em 0.1em;
  border-radius: 2px;
}
</style>

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _header: '' -->

# Will our computers keep getting faster?

<div class="rule"></div>

Moore's Law, and the physical limits of computer power

<!--
⏱ 20 s
Good morning everyone. For sixty years, computers have doubled in power every two years. Today I want to ask a simple question: can this really continue? I will show you what is slowing us down, and what engineers are trying to do about it.
-->

---

## The visible face of progress

# From 1977 to 2019

<div class="film">
<figure><img src="img/starwars.jpg" alt="Star Wars, 1977"><figcaption>1977</figcaption></figure>
<figure><img src="grogu.jpg" alt="The Mandalorian, 2019"><figcaption>2019</figcaption></figure>
</div>

Same story, same galaxy — and yet **everything looks different**.

<!--
⏱ 20 s
Look at these two films, fifty years apart. The story is the same, the galaxy is the same. But everything else looks different. That difference is not a better camera: it is the computing power used to create every single image.
-->

---

## Where the power goes

# Every pixel is a calculation

![bg right:40% cover](img/gpu.jpg)

- A modern shot: millions of pixels, thousands of frames
- Each pixel simulates how **light behaves**
- More computing power = more realism, in less time

<!--
⏱ 20 s
A modern visual effect is not painted; it is calculated. Each pixel simulates how light bounces around a scene, and a single shot contains millions of them. More computing power means more realism in less time. That is why this industry needs ever-faster chips.
-->

---

## Three questions

# What we will see

- **One** — the law that made this progress possible
- **Two** — the physical wall it is now hitting
- **Three** — how computing has to change

<!--
⏱ 20 s
Here is the plan. First, the law that made this progress possible. Second, the physical wall that this law is now hitting. And third, how computers will have to change if they can no longer simply shrink. Let's start with the law itself.
-->

---

## The law

# Exponential growth since the 1970s

![bg right:50% contain](moore.png)

- 1971: the Intel 4004, **2 300 transistors**
- Today: a GPU, **80 billion transistors**
- Not a straight line — a curve that accelerates

<!--
⏱ 20 s
Here is the number of transistors per chip since the nineteen seventies. It is not a straight line: it is an exponential curve. The first commercial microprocessor, in nineteen seventy-one, had about two thousand three hundred transistors. Today's chips contain tens of billions.
-->

---

## Seventy years of shrinking

# From one transistor to eight billion

<img class="banner" src="transistorAugmentation.png" alt="Transistor counts from the 1950s to the 2010s">

- 1950s: a transistor you can **see with your eyes**
- 2010s: **8 billion** of them on a single chip
- And the number keeps doubling every two years

<!--
⏱ 20 s
This picture tells the same story in a simpler way. In the nineteen fifties, a transistor was a single visible component. Seventy years later, one chip contains eight billion of them. And according to Moore's Law, that number doubles roughly every two years.
-->

---

## The building block

# A switch, repeated billions of times

![bg right:40% cover](img/die-macro.jpg)

- A transistor is just an **on/off switch**
- It is the basic brick of every computer
- More transistors = **more calculations per second**

<!--
⏱ 20 s
So what is a transistor? It is simply a switch with two states, on and off. That is the basic brick of every computer. One switch gives you one bit; billions of them, switching billions of times per second, give you the computer in your pocket.
-->

---

<!-- _class: statement -->

## The problem

# But can this really continue?

Are our computers going to get faster?

<!--
⏱ 20 s
But here is the question I want to ask today. This growth is extraordinary, but it is also physical: it uses atoms, energy and money. So can it really continue? Are our computers going to keep getting faster? Let's look at the wall.
-->

---

## The first surprise

# They did not grow. They shrank.

<div class="duo">
<figure><img src="oldpc.png" alt="A 1980s desktop computer"><figcaption>Then</figcaption></figure>
<figure><img src="newpc.png" alt="A modern laptop"><figcaption>Now</figcaption></figure>
</div>

Same idea, smaller components — and ever smaller transistors.

<!--
⏱ 20 s
Here is something we forget. Since the nineteen seventies, our computers have not grown: they have shrunk. The first desktop machines took up a whole desk; today's laptop is thinner than a book. And inside, the components shrank with them, especially the transistors.
-->

---

## An analogy

# A wall of concrete, a wall of paper

<div class="film">
<figure><img src="img/concrete-wall.jpg" alt="A concrete wall"><figcaption>You stop</figcaption></figure>
<figure><img src="img/paper.jpg" alt="Sheets of paper"><figcaption>You go through</figcaption></figure>
</div>

Same runner, same speed — **a different wall**.

<!--
⏱ 20 s
Imagine you are running. In front of you, a thick concrete wall: you stop. Now imagine a sheet of paper: you go straight through it. Same runner, same speed, but a different wall. Keep that image in mind, because this is exactly what happens inside our chips.
-->

---

## What happens inside

# The wall between transistors gets thinner

- Transistors are packed **closer and closer** together
- The insulating barrier between them becomes **thinner**
- The current crosses it when it should not

<!--
⏱ 20 s
In a chip, transistors are separated by an extremely thin insulating barrier, called the gate. As we shrink transistors to fit more of them, that barrier becomes thinner and thinner. And one day, the electric current crosses it, even when the switch is supposed to be off.
-->

---

## The tunnel effect

# The wrong lane wins the race

![bg right:38% cover saturate:0.85](img/lanes.jpg)

- In the 100 m final, you run so fast you end up in the next lane
- The **wrong runner** is declared the winner
- In a chip: the wrong data arrives in the wrong place

<span class="credit">Photo: Uoaei1 · CC BY-SA 4.0 · Wikimedia Commons</span>

<!--
⏱ 20 s
Physicists call this the tunnel effect. Imagine the hundred-metre final: you run so fast that you end up in the next lane, and the wrong runner is declared the winner. In a computer it is the same: a bit of data jumps to the wrong place, and the result is wrong.
-->

---

## A second problem

# And it gets hot. Very hot.

![bg right:38% cover](img/heatsink.jpg)

- More transistors = more **electrical resistance**
- The circuit heats up and cannot evacuate it
- Heat slows the chip down and wastes energy

<!--
⏱ 20 s
And there is a second problem: heat. More transistors packed together means more electrical resistance, and the circuit heats up. That heat cannot escape easily, so the chip slows itself down to protect itself. In data centres, cooling now costs almost as much as the computers.
-->

---

<!-- _class: statement -->

## The conclusion

# The end of Moore's Law

Smaller transistors cause errors and heat. That is the wall.

<!--
⏱ 20 s
So we reach a conclusion: we cannot keep adding more, smaller transistors without causing calculation errors and overheating. The famous doubling every two years is coming to an end. This is what engineers call the end of Moore's Law. So, what do we do about it?
-->

---

## Solution one

# Dark silicon: turn parts off

![bg right:38% cover saturate:0.7](img/wafer.jpg)

- We can no longer cool the whole chip
- So we **switch off** part of it
- And specialise what remains: video, AI, radio

<span class="credit">Photo: R. B. B. · CC BY-SA 4.0 · Wikimedia Commons</span>

<!--
⏱ 20 s
The first answer is called dark silicon. Since we can no longer cool every part of the chip at full speed, we simply switch part of it off. The rest is specialised: one area for video, one for artificial intelligence, one for the radio. Less speed, but far less heat.
-->

---

## Solution two

# New materials, new problems

![bg right:38% cover](img/mine.jpg)

- Denser transistors need new materials, like **ruthenium**
- Much rarer than copper: new mines, new pollution
- Technically possible, **ecologically expensive**

<span class="credit">Photo: W. Kropfl · CC BY-SA 3.0 · Wikimedia Commons</span>

<!--
⏱ 20 s
The second answer is to change the material. To pack transistors even more tightly, we can replace copper with metals such as ruthenium. But ruthenium is much rarer than copper: it needs new mines, new infrastructure and a lot of energy. Technically possible, but ecologically very expensive.
-->

---

## Solution three

# Who is going to pay?

![bg right:34% cover](img/banknotes.jpg)

- A new factory: **tens of billions of dollars**
- Research on new materials: years, with no quick profit
- So very few companies do it at scale

<!--
⏱ 20 s
And the third answer is money. A new chip factory now costs tens of billions of dollars, and research on new materials takes years with no quick profit. Making these technologies cleaner would be extremely expensive. So very few companies can afford to do it at scale.
-->

---

## The new normal

# No more doubling every two years

- Performance still improves, but **slowly**
- A few percent per year — not a factor of two
- We are now waiting for the **next big idea**

<!--
⏱ 20 s
So what does this mean for our computers? Quite simply: performance will not double every two years any more. We still get small regular gains, a few percent per year, but not a factor of two. We are now waiting for the next big technological idea.
-->

---

## Where computing goes next

# Different tools, and light instead of copper

![bg right:38% cover](img/fiber.jpg)

- Diversify: GPUs, AI accelerators, specialised chips
- Accept **bigger components** again
- Connect them with **optical fibre**, not copper

<span class="credit">Photo: Peter Krauss · CC BY 2.0 · Wikimedia Commons</span>

<!--
⏱ 20 s
So where is computing going? Two directions. First, diversifying the tools: graphics processors, AI accelerators, chips designed for one single job. Second, accepting bigger components again, but connecting them with optical fibre instead of copper wire, because light travels faster and heats much less.
-->

---

## Conclusion

# The next leap will be a new idea, not a smaller transistor

- Moore's Law was a **promise**, not a law of physics
- Today's wall is physical, economic and ecological
- The next breakthrough is still to be invented

<span class="note">Thank you — any questions?</span>

<!--
⏱ 20 s
To conclude: Moore's Law was never a law of physics, only a promise that industry kept for sixty years. Today the wall is physical, economic and ecological. The next great leap in computing will not come from a smaller transistor, but from a new idea. Thank you for listening.
-->

<script>
(function () {
  var STEP_MS = 20000;

  if (new URLSearchParams(location.search).get('autoplay') === '0') return;
  if (/view=(overview|presenter)/.test(location.search)) return;

  function arrowRight() {
    var event = new KeyboardEvent('keydown', {
      key: 'ArrowRight', code: 'ArrowRight', bubbles: true, cancelable: true
    });
    Object.defineProperty(event, 'keyCode', { get: function () { return 39; } });
    Object.defineProperty(event, 'which', { get: function () { return 39; } });
    document.dispatchEvent(event);
  }

  var timer = null;
  function stop() { if (timer) { clearTimeout(timer); timer = null; } }
  function start() {
    stop();
    timer = setTimeout(function () { arrowRight(); start(); }, STEP_MS);
  }

  document.addEventListener('visibilitychange', function () {
    if (document.hidden) stop(); else start();
  });

  start();
})();
</script>
