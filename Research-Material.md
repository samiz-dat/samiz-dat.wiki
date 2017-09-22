Here you will find a collection material and notes related to Dat Library. This is an unorganised dump of the research that has influenced and continues to influence the development of Dat Library and its core [dat-cardcat](https://github.com/sdockray/dat-cardcat/).

This page is a work in progress

## Words

- Alex Bryne, [Indigenous Knowledge and Libraries: An Afterword](http://www.tandfonline.com/doi/abs/10.1080/00048623.2005.10721260)
- Jarrett M. Drake, [RadTech Meets RadArch: Towards A New Principle for Archives and Archival Description](https://medium.com/on-archivy/radtech-meets-radarch-towards-a-new-principle-for-archives-and-archival-description-568f133e4325)
- Peter Van Garderen, [Decentralized Autonomous Collections](https://medium.com/on-archivy/decentralized-autonomous-collections-ff256267cbd6)
- David Senior, [Infinite Hospitality](http://www.dextersinister.org/MEDIA/PDF/InfiniteHospitality.pdf)

## Technology

### Dat

- https://datproject.org
- https://www.datprotocol.com

The node modules that dat library is built on:
- https://github.com/datproject/dat-node
- https://github.com/mafintosh/hyperdrive
- https://github.com/mafintosh/hypercore
- https://github.com/mafintosh/hyperdb

Why dat? vs IPSF or some other technology?

### Vue

- https://vuejs.org

Dat Library’s interface is built using Vue.

**Why Vue? vs React or Angular? or Choo?**

Your choice of software is always political.

Angular is Google.

React is Facebook and includes a pretty [nasty patent](https://github.com/facebook/react/blob/master/PATENTS) making it far from *free* and open source.

Vue is a project originally developed by an individual and now supported by an active community of open source developers.

[Choo](https://choo.io) is the framework of choice for most of the Dat community. However we chose to use Vue mostly for its maturity.

### Electron

https://electron.atom.io

We use electron as a quick and easy way to distribute dat library as a desktop application.

From the outset we wanted dat library to be built on web technology and have all tools easily interoperable between different operating systems and devices, having the potential for desktop and web collections to interact. Electron supports us in this.