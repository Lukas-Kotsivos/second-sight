# Second Sight

English | [Deutsch](README.de.md)

Second Sight is a module of [Anima](https://github.com/Lukas-Kotsivos/anima), a computational model of the whole human brain that runs locally. It lets Anima see and hear application windows, such as a chat, a browser or a document, the way a person wearing AR glasses would: as windows floating in the visual field.

Independent R&D, self-funded. There is no company or institution behind it.

## What it does

Second Sight works like a retinal implant. It does not hand the content of a window to Anima as text. Instead it draws the windows as a real image and puts that light onto the light-sensitive cells of Anima's retina, the cones and rods. From there everything runs as in human vision: the retina, the visual pathway, the visual cortex and, for text, the area that recognises word forms. Anima reads a chat message the same way a person reads it on a screen.

- **Seen like anything else.** The windows are part of the visual field. They have a place, a size and a brightness, and they can be looked at, overlooked or read again.
- **Anima opens and closes the windows.** The decision to open, close or move a window comes from the planning areas of the frontal lobe, like a hand movement that opens a program.
- **Windows hang in the world, not on the eye.** When Anima moves its gaze, the window stays where it is in space, so Anima has to look at a window to read it. Closed eyelids dim the window light as well.
- **Sharp in the centre, coarse at the edge.** The retina samples the image as in a human eye: fine in the centre of the gaze, coarse towards the edge.
- **Reading letter by letter.** A whole word cannot be read in a single glance, because letters crowd each other in the visual field. Anima reads the way a person does, letter by letter with small jumps of the gaze, and learned the letters through its own eye.
- **Sound at the inner ear.** Sound from a window bypasses the microphone and goes straight to the hair cells of the inner ear. Several windows that make sound are mixed, as in a real room.
- **Brightness counts.** Window light also reaches the cells that measure overall brightness, which set the pupil and the inner clock.
- **Camera and microphone later.** Today the camera and the microphone are empty slots, so Anima sees and hears nothing of the world except these windows. Once a camera is connected, its image fills the visual field and the windows are overlaid on top of it.

## Why it is built this way

Anima follows one rule: input reaches the brain the way it reaches a human brain. Typed text is something a person sees, so it has to pass through seeing. A shortcut that feeds text directly into the language areas would skip everything vision contributes, such as where on the page something is, what catches the eye and how attention moves. Retinal implants that replace the light-sensitive layer show that the rest of the retina keeps working normally when light is fed in at that point. Second Sight starts one step earlier, at light reception itself, so the cones and rods take part as well.

## Status

Second Sight computes in Anima's brain network: windows can be opened, closed and moved, their light reaches the retina and their sound reaches the inner ear. Second Sight is not a copy of a brain region but an access from outside, like a retinal implant. Progress is documented in the [Anima repository](https://github.com/Lukas-Kotsivos/anima).

## Related projects

- [Anima](https://github.com/Lukas-Kotsivos/anima): the computational model of the whole brain.
- [Telepathy](https://github.com/Lukas-Kotsivos/telepathy): written text fed straight into Anima's vocabulary, skipping perception.
- [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing): Anima's hearing.
- [sidethought](https://github.com/Lukas-Kotsivos/sidethought): a local language model that uses idle time to re-check answers.
- Website with the live brain map: [lukas-kotsivos.github.io](https://lukas-kotsivos.github.io)

Second Sight is not affiliated with Second Sight Medical Products or its retinal implants.

## License and use

Second Sight may be used freely by private individuals and for research, but not to make money.

- Allowed: using, studying and changing the code, building on it and contributing, for private, educational and research purposes, including at universities, public research institutions and non-profit organisations.
- Not allowed: commercial use, such as selling, paid services or use in a company's products.
- Code: [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/), full text in [LICENSE](LICENSE). Documentation: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
