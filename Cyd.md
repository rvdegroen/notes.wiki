# Cyd Stumper?

# Who is Cyd Stumper?

She is a creative developer. She started in 2014 in CMD. She wasn't good at Javascript, but she managed. She started in 2017 this webdev minor. She also said that during the minor you're learning the basics and during her intership she learned the "real work".

She worked at Matiz at first but in 2020 they quit, and since then she's been a freelancer.

She also works as Awwards jury, where you can send your work and can win awards with.

She also works for FDMD.

She also worked for Talpa.

She also made a website for Salalli.

She used GSAP and Flip for some of these website.

# Why are there so many websites, that win awards, inaccesible?

These are some reasons that she thinks why this is:

1. Alot of devs are "self-thaught" and they simply don't know of accesibility.
2. Does that mean that the jury sucks at grading them? The short answer is: yes, she long answer is: no.
   This is because accesibility is just 1/6 of the whole "grade", so accesibility isn't the biggest problem.

## What did she show us?

She showed us how the jury graded the websites. She also showed us websites she couldn't control with the keyboard and websites that were graded well on responsiveness, but weren't responsive at all.

## Common mistakes in creative websites

1. Removing ability to select text
2. Removing focus styles with no replacement
3. Removing native scrolling functionality
4. Omitting alternative text in buttons/images/etc.
5. Not adding a text alternative to letter animations
6. Not responding prefers-reduced-motion

# The curse of bad defaults

Bad defaults are referred to for example outlines or user-select: none, these are bad, because you remove the accesibility for a user by doing this.

Lenis works good for smooth scroll, because it will go to the right position. They're working with position sticky and to make scroll snap working in it.

# Tips

1. Rethink your defaults, your resets, your go-to code snippets
2. Add text alternatives to letter/word/line animations
3. Consider native functionality in virtual scrolling libraries
4. Respect user settings with animations

- She follows greensock on twitter to keep updated (GSAP)
- She also recommends to look at awwwards, for inspiration and maybe also what not to do

# Live Coding

Ze gebruikte GSAP en SplitText om de text te splitten. Verde

aria-hidden="true" - text wordt niet voorgelezen voor screenreaders

add.()"prefers-reduce-motion))

stagger: amount = hoelang een animatie duurt

alle letters astaan in losse spannetjes: command find gebruiken: split.revert na de hele animatie

# Questions

- hoe zet je dan wel text alternative to letter animations?
