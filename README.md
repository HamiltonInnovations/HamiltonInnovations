<img src="assets/logo.png" width="72" align="right" alt="Bionic Partner logo">

# Jesse Hamilton · Hamilton Innovations

I build personal AI systems that run on your own hardware.

### Bionic Partner
*2020 to now · private · [bionicpartner.ai](https://bionicpartner.ai)*

One goal: take care of 100% of your day-to-day digital needs. A personal AI Partner hosted on your own computer, with one interface across Mac, iPhone, Apple Watch and CarPlay. Long-term memory you can correct and redact, live voice, owner-set rules and approvals, and post-quantum encryption.

<p>
<img src="assets/chat-computer.jpg" height="300" alt="Chat on the computer: the Partner asks for a yes before adding a calendar event that invites someone">
<img src="assets/chat-iphone.jpg" height="300" alt="The same conversation on iPhone">
<img src="assets/chat-watch.jpg" height="170" alt="The Partner on Apple Watch">
</p>

<sub>One conversation on the computer, iPhone and Apple Watch. These are the interface designs the app is built to, shown with invented sample data.</sub>

<p>
<img src="assets/orb-conversation.gif" width="300" alt="The Partner&#39;s orb in a short spoken exchange: it says hello, asks what to be called, is named Nova, says what it is for and says goodbye, with captions underneath">
</p>

<sub>The Partner&#39;s orb in a short spoken exchange, with captions. This is the app&#39;s own orb code playing a scripted sample conversation, not a recording of a live call. Shown here without sound: <a href="https://github.com/HamiltonInnovations/HamiltonInnovations/raw/main/assets/orb-conversation.mp4">download the video with sound</a> (the voices are generated).</sub>

TypeScript core, Rust engines and desktop shell, SwiftUI clients, SQLite. About 2,500 merged pull requests. The main branch accepts a change only after a required check passes on a self-hosted fleet of eight CI runners.

### DSiHub
*Distributed Software Intelligence Hub · private · pre-alpha*

An AI software factory: many coding harnesses on many machines working together to turn an idea into a plan and a built app. Rust and TypeScript.

### How I work

I design the architecture and direct teams of AI coding agents across several machines: nearly 15,000 contributions in the last year (the graph below). The working rule is that **done means proven**:

- Every change shows its proof (the test, the measured number, the screenshot), not a claim that it works.
- The agent that built a change does not grade it; a fresh reviewer reads the risky ones.
- Anything that cannot be undone (sending, paying, deleting, publishing) waits for a person.
- A mistake corrected twice becomes an automated check.

The code is private and proprietary. I'm glad to walk through it or grant read access on request.
