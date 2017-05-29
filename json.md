# Standard Format for Graminae

The format is stored in JSON.
The aim of this format is to be read and write by MTG datastructure.

First, we focus on two applications: phenotyping and simulation of Graminae.

## Metadata
* scales: [(name, index)] with index in [0, N] and name is a string (ontology?)
    * scale 1 : Canopy
    * scale 2 : Plant 
    * scale 3 : Axis
    * scale 4 : Phytomer
    * scale 5: Organ

* Module / Label / Symbol (facultatif)
    * name : ontology id, scale

* Plus the [Metadata](http://rootsystemml.github.io/format/metadata) define for RSML  

## Structure

## Thesaurus