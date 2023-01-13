Welcome to the Kulip wiki!

# Description

Kulip was created to speed up development by providing a set of common functionality for Unity projects. 

Kulip makes extensive use of ScriptableObjects over statics.

# Overview

## ScriptableObjects

`TimeSO` scriptable objects are a single reduced instance of Unity's `Time` class, with functionality for scaling and pausing time. This allows you to have multiple `TimeSO`s at different scales, so that different GameObjects act at different rates. It also allows pausing the game without changing `Physics.timeScale`.