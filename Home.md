# Ket Lab

I wanted a place to learn quantum computing where the equations move, so I built one. You write Qiskit or PennyLane code, and as you type, the platform shows what each gate does to the state. Put the cursor on a line and the Bloch spheres and amplitudes show the state right after it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/step-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/step-light.gif" alt="Lesson 1.6, quantum teleportation. The cursor moves down the code one line at a time and the three Bloch spheres follow: Alice's state starts on qubit 0, the qubits become entangled, and after Bob's correction the same state is on qubit 2.">
</picture>

<sub>Lesson 1.6, teleportation. Alice's unknown state starts on qubit 0. Halfway through, the qubits are entangled, and their Bloch vectors shrink inside the spheres. After the two measured bits and Bob's correction, qubit 2 holds the vector qubit 0 started with.</sub>

It is built for one person studying on their own. There are no accounts, teachers or deadlines, and your progress stays with you.

## What studying here looks like

Each lesson has three parts side by side: the theory on the left, your code in the middle, the quantum state on the right. The theory explains one idea with a worked example. Then you get a mission, for example "prepare the Bell state |Φ⁺⟩ on qubits 0 and 1", and the Check button tells you whether your circuit does it.

The check compares physics, not text, so any circuit that reaches the right state passes. If you are stuck there are hints, and after the hints a commented solution. Many lessons also have an optional, harder challenge.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/check-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/check-light.gif" alt="Lesson 1.5. Two Hadamard gates fail the check with a fidelity of 50%; after the first hint, a CNOT replaces the second Hadamard and the check passes with a fidelity of 100%.">
</picture>

<sub>Lesson 1.5. Two Hadamards put both qubits in superposition, but each one stays independent of the other, so Check reports a fidelity of 50%. The first hint asks which gate makes the second qubit follow the first. With a CNOT in place of the second H, the fidelity is 100%.</sub>

The lessons follow Nielsen & Chuang and the IBM Quantum Learning courses, and each one says where to read more, down to the section and the page. Every reference points to a page someone checked; the list is in [docs/verified-references.md](https://github.com/orlandomotapires/ket-lab/blob/main/docs/verified-references.md).

## Lab, glossary and notes

There is a free lab with ready examples and OpenQASM export, a glossary of 142 terms, a notes drawer for each lesson, and a search that covers lessons, notes and terms.

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/lab-dark.png">
        <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/lab-light.png" alt="The free lab with a two-qubit Bell circuit, its Bloch spheres and amplitudes.">
      </picture>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/export-dark.png">
        <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/export-light.png" alt="The export dialog showing the Bell circuit as OpenQASM 3.">
      </picture>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>The free lab, for any circuit you want to try</sub></td>
    <td align="center"><sub>Any circuit exports to OpenQASM 3 or 2</sub></td>
  </tr>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/notes-dark.png">
        <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/notes-light.png" alt="Lesson 1.3 with the notes drawer open beside the state panel.">
      </picture>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/glossary-dark.png">
        <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/glossary-light.png" alt="The glossary page, with a filter and each term linked to the lesson that introduces it.">
      </picture>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Notes sit next to the lesson and save as you type</sub></td>
    <td align="center"><sub>Each glossary term links to the lesson that introduces it</sub></td>
  </tr>
</table>

## Pages

- [[Curriculum]]: the seven tracks and what each one covers
- [[Running locally]]: setup, where progress is saved, Docker
- [[Architecture]]: how the interface, the engine and the content fit together, and what each module is responsible for
- [[CI and releases]]: the GitHub workflows, how a release is cut, dependency updates
- [[Development]]: tests and how the lessons are checked
