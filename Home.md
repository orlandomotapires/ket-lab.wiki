# Ket Lab

I wanted a place to learn quantum computing where the equations move. This is it: you write Qiskit or PennyLane code, and while you type, the platform shows what each gate does to the state. Put the cursor on a line and the Bloch spheres and amplitudes show the state right after it.

It is built for one person studying on their own. There are no accounts, teachers or deadlines, and your progress stays with you.

## What studying here looks like

Each lesson has three parts side by side: the theory on the left, your code in the middle, the quantum state on the right. The theory explains one idea with a worked example. Then you get a mission, for example "prepare the Bell state |Φ⁺⟩ on qubits 0 and 1", and the Check button tells you whether your circuit does it.

The check compares physics, not text, so any circuit that reaches the right state passes. If you are stuck there are hints, and after the hints a commented solution. Many lessons also have an optional, harder challenge.

The lessons follow Nielsen & Chuang and the IBM Quantum Learning courses, and each one says where to read more, down to the section and the page. Every reference points to a page someone checked; the list is in [docs/verified-references.md](https://github.com/orlandomotapires/quantum_learning_plataform/blob/main/docs/verified-references.md).

Around the lessons there is a free lab with ready examples and OpenQASM export, a glossary of 142 terms, a notes drawer for each lesson, and a search that covers lessons, notes and terms.

## Pages

- [[Curriculum]]: the seven tracks and what each one covers
- [[Running locally]]: setup, where progress is saved, Docker
- [[Architecture]]: how the interface, the engine and the content fit together
- [[Development]]: tests and how the lessons are checked
