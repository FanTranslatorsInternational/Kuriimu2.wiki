## Home
1. <a href="#order">Order to read</a>
1. <a href="#motivation">Motivation</a>
1. <a href="#project-description">Project Description</a>
1. <a href="#dependency-map">Dependecy Map</a>

<a name="order" />

## Order to read

This wiki is best understood if you read the pages in the following order:<br>
[[Kontract]]<br>
[[Plugins]]<br>
[[Kore]]<br>
[[Komponent]]

Then you can read all other pages without problems or too much unknown cross references.

<a name="motivation" />

## Motivation

In the vast jungle of separate tools for every single game that might be out there, we thought of making a tool that culminates different file types of games into one tool. Thus <a href="https://github.com/IcySon55/Kuriimu">Kuriimu</a> was born.

Over the course of the last 2 years, we gathered much experience. Not only in reverse engineering of file formats of different platforms, but also in designing software in general.

This culminated into Kuriimu 2, which is meant to be even more modular and platform-independant over its course of development.

<a name="project-description" />

## Project Description

Like its <a href="https://github.com/IcySon55/Kuriimu">predecessor</a>, Kuriimu 2 still aims to be a general toolkit for common users and fan translators to get their translation organized better.

Kuriimu 2 is also meant to provide developers with a standard set of libraries for most common operations in reverse engineering like cryptography, compression, image conversion and interpretation, and more.

Each developer can write their own plugins for our toolkit through our main interfaces or just use the various libraries of our framework in their own tools (in compliance to our license).

<a name="dependency-map" />

## Dependency Map

![Dependency Map](https://i.imgur.com/EOZfsxx.png)

The above image shows the current dependency chain of the components in Kuriimu 2.

While [[Kontract]] is the absolute core of everything, containing all main interfaces, [[Kore]] is an encapsulation of loading files, managing information exposition and doing the groundwork for a modular user interface.

A user interface can be any GUI or a command line representation. A developer can decide if they want to use our already prepared user interfaces or developing their own, depending on [[Kontract]] and [[Kore]].

A plugin is a nearly independant chunk of software, which needs to inherit from the main interfaces in [[Kontract]] to be used in the user interfaces. A plugin can also reference other plugins or framework/3rd-party libraries, such as [[Kryptography]], [[Komponent]], etc.

[[Komponent]], [[Kryptography]], [[Kompression]] and [[Kanvas]] are all completely independant libraries by Kuriimu 2. They don't inherit each other or the main interfaces of [[Kontract]]. This way they can be used in every other project as well, completely independant from Kuriimu 2 (in compliance to our license).