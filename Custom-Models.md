This page describes the details of creating custom Lightsaber models.

* Your models **must** act as a weapon model, so it attaches to your hand. Standard Source Engine rules apply here.
  * The model **must** have a bone named `ValveBiped.Bip01_R_Hand` 
* Your models **must** have attachments for each blade:
  * blade1
  * blade2
  * blade3 - etc, format for normal blades
  * Attachment angle/direction in the `.qc` dictates the blade direction
* Your models **can** have attachments for each quillon (Kylo Ren Lightsaber-like sideguards):
  * quillon1
  * quillon2
  * quillon3 - etc, format for Kylo Ren-like crossguard blades.
  * Same rule as blades for the angle
* There is no hardcoded limit for number of blades or quillons, but common sense should apply - The more you add, the less performant the Lightsaber will be with your model