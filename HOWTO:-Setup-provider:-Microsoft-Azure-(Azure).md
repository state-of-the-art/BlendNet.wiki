This document describes how to setup your Azure account to use it in BlendNet.

## Video reference

* v0.4: TODO

## Performance

Useful info to compare with the other providers:

* Configs:
   * Manager: 1CPU (Standard_D1_v2 $0.07/H)
   * Agents: 3x, 2CPU (Standard_A2_v2 $0.091/H)
   * Cheap agents disabled
* Upload blendnet to storage: **6s**
* Manager run: **446s**
* Manager rerun (already existing instance): **30s** 
* Render frame blendnet-test-project (upload, run agents, render, get compose): **992s**
* Rerender frame blendnet-test-project (same but agents active and cache here): **539s**

TODO