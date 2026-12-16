# AeroSysProp: description of new sets


## evaporation3

What changed compared to evaporation2?
  -For counting the number of carbon and in-chain oxygen atoms, the oxygen in ether groups was only being counted when it connected to a carbon and a chain of at least two carbons, whereas now it need only connect to one carbon on either side.
  -For the topology (t) group, miscounting of fused rings was returning erroneous ring number. Some carbons with a t value of two (single bonds to two carbon or non-hydroxyl oxygens) were being miscounted as one.
  -For the nitrate group (−ON(=O)=O), groups were being missed as the charges per atom were not specified.
  -For the carbonyl group, where the group contained a saturated carbon, i.e. O=C=C, was being omitted.
  -For the ester group, ester at the end of a chain were being omitted, as were esters that are part of an acid anhydride group, as were esters that are part of a dialkyl peroxide group. Since neither the acid anhydride or dialkyl peroxide group are otherwise treated by EVAPORATION, their ester sub-groups are not counted.
  -For the polyacrylonitrile group, charges were stated for the nitrate sub-group to allow identification. 
  -For the hydroxyl group, there was a limitation that the carbon atom of the hydroxyl group, when double bonded to a carbon atom on one side needed to bond to a carbon with four connections on the other side, but this four connection condition was unnecessary and has been removed. 
  -For the carboxylic acid group, previously the group needed to bond to a carbon atom, but this excluded counting for component like formic acid, therefore this requirement was removed.
  -For X on a ring, the carbon was being double counted if it connected to both a hydroxyl and a hydroperoxide group or another hydroxyl group; the hydroxyl was being omitted if it did not have four connections
  -For alkenoic alcohols, the carbon of the hydroxyl group had to neighbour a carbon with a carbon-carbon double bond, but now relative positioning is not considered, rather as long as the carbon-carbon double bond and a hydroxyl group are present, this descriptor is registered 
  -For C=O of CL type at alpha-position per carbonyl group, the definition of carbonyl-like was loosened so that carbonyl peroxide groups could be included along with esters and peroxy acycl nitrates
  -For C=O of CL type at beta-position per carbonyl group, carbons between the carbonyl groups were allowed to have functional groups but this is now disallowed, also the definition of carbonyl-like was loosened so that carbonyl peroxide groups could be included along with esters and peroxy acycl nitrates
  -For functional groups (not CL type nor acid) at α-position present per carbonyl group, different carbonyl groups that shared such a neighbour were only being counted as one, whereas two is correct, e.g. two (should be three) was counted for O=CCC(=O)C(O)=CC(=O)C(OO)C=O
  -For functional groups at α-position present per hydroxyl group, was not counting functional groups on carbons that branched away from the alcohol, e.g. was counting three rather than four for OC(C=O)C(=O)(OOC(C=O)C(O)C=O)
  -For number of C=O (CL type) at α-position per acid group, the coefficient for the b parameter was set to 1817.60, but this has been corrected to 1817.69
    

Reference
Original Evaporation paper (doi.org/10.5194/acp-11-9431-2011), with DOI for paper dealing with relevant updates to be provided once published. RBISA website implementation of EVAPORATION: https://tropo.aeronomie.be/models/evaporation

Who made the change and when
Simon O'Meara and Freya Stanley, University of Manchester, simon.omeara@manchester.ac.uk, 2026

Whether anything other than the SMARTS patterns and coefficients changed
Yes, the treatment of some groups in groups.py was changed, especially those dealing with position-dependent groups.

## simpol2

What changed compared to simpol?
  -For counting the number of carbons on the acid-side of an amide, the carbon contained in the amide group was being omitted (whereas the example for n-propyl-butyramide in Pankow and Asher 2008 counts the amide carbon), and the carbons on the non-acid-side of the amide bond were being counted, e.g. CC(C)C(=O)N(C)CC
  -For counting the number of aromatic rings, 9- and 10- membered rings were omitted and some fused rings were omitted, e.g. c1ccc2c(c1)cc3ccc4cccc5c4c3c2cc5
  -For counting the number of non-aromatic rings, 9- and 10- membered rings were omitted, e.g. C/C1=C/CCC(=C)C2CC(C)(C)C2CC\\1 and some fused rings were omitted, e.g. C1(O)C=CC2OOC1C2O[O]OC3CC4CC(C3(C)O)C4(C)C
  -For counting the non-aromatic C=C bonds only double bonded carbons when both carbons had three connections were counted, but now double bonded carbons are unlimited by their number of connections, e.g. O=C=CC(OO)C(=O)C(O)C(=O)O 
  -For counting the number of hydroxyl groups attached to non-aromatic carbon, only those attached to carbons that were connected to a total of four atoms were counted, whereas now the non-aromatic carbon may be connected to any number of atoms except by double bond to an oxygen, as this would make a carboxylic acid, e.g. CC(=O)C(=O)C(O)=CC(=O)C(O)C(=O)OO. Following the justification in Bezaatpour et al. 2025, we do allow counting of a hydroxyl functional group to aliphatic non-carbons, such as in dimethylhydroxylamine. 
  -For counting the number of aldehyde groups, the aldehyde group had to connect to a carbon atom, but this precluded counting the aldehyde group of formaldehyde (connected to no carbons). Also, zwitterionic peroxy groups were being mistakenly counted as aldehyde groups, e.g. [O-][O+]=Cc1ccccc1
  -For counting the number of ketone groups, zwitterionic peroxy groups were being mistakenly counted as ketone groups, e.g. [O-][O+]=C(COO)C
  -For counting the number of carboxylic acid groups, the carboxylic acid group had to connect to a carbon atom, but this precluded counting the carboxylic acid group of formic acid (connected to no carbons), i.e. OC=O
  -For counting the number of ester groups unless there is a nitro group bonded to the acid side carbon chain of the ester, ester groups connected to aromatic carbons where being omitted from counting, e.g. COC(=O)c1ccccc1 as was the case of the ester group connecting to a hydrogen (methyl ester). Additionally, ester groups were being mistakenly counted when there was a nitro group bonded to the acid side carbon chain of the ester. Additionally, no ester groups were being counted in the case of CC(=O)OC(=O)C, whereas this now counts one ester group
  -For counting the number of ether (alicyclic) groups, only those ether groups containing carbons connected to four atoms were being counted, whereas this restriction is now lifted, e.g. C1OC=CCC1
  -For counting the number of aromatic ether groups, esters were being misidentified as aromatic ether groups, specifically, for the case of c-O-C(=O)(R), an aromatic ether group was being counted, whereas only an ester group is now counted, e.g. CC(=O)Oc1ccccc1
  -For counting the number of primary amines, any hydroxyl groups that replace one or both of the hydrogens connecting to the nitrogen atom of the amine would mean the primary amine group was not counted, e.g. CNO
  -For counting the number of secondary amines, any hydroxyl groups that replace the hydrogen connecting to the nitrogen atom of the amine would mean the secondary amine group was not counted, e.g. CN(C)O
  -For counting the total number of primary amide groups, SMARTS for primary (group 22), secondary (group 23) and tertiary (group 24) amide groups were updated so that the carbon atom of the amide does not need to connect to a carbon atom, ie., amide groups can terminate a chain. 
  -For counting the total number of peroxyacyl nitrate (a.k.a. carbonylperoxyacid) groups present, SMARTS changed so that the carbonyl part could be represented by any aliphatic atom
  -For counting the number of nitrophenols, the number of aromatic nitros was being counted, but these are included in Group 16, therefore the correction means only aromatic hydroxyls are counted for the nitrophenol group when an aromatic nitro is present, e.g. CCCc1cc(cc(N(=O)=O)c1O)N(=O)=O
  -For counting the number of nitroesters, nitroesters were being mistakenly classified as esters, e.g. 'CC(C(=O)OC)[N+](=O)[O-]
    

Reference
Original SIMPOL.1 paper ([doi.org/10.5194/acp-11-9431-2011](https://doi.org/10.5194/acp-8-2773-2008)), with DOI for paper dealing with relevant updates to be provided once published. VaPOrS implementation of SIMPOL.1 (Bezaatpour et al. 2025): https://doi.org/10.5194/gmd-18-9189-2025

Who made the change and when
Simon O'Meara and Freya Stanley, University of Manchester, simon.omeara@manchester.ac.uk, 2026

Whether anything other than the SMARTS patterns and coefficients changed
Yes, the treatment of some groups in groups.py was changed, especially those dealing with position-dependent groups.