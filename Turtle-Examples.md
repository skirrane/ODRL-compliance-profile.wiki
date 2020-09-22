# Set of Examples to Test

## Namespaces

```ttl
@prefix gdprcp: <https://ai.wu.ac.at/policies/gdprcp/odrl-gdpr-compliance-profile/> .
@prefix odrl: <http://www.w3.org/ns/odrl/2/> .
@prefix ocp: <https://ai.wu.ac.at/policies/ocp/odrl-compliance-profile/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix test: <https://ai.wu.ac.at/policies/gdprcp/test/> .
```

## Permissions

```ttl
gdprcp:GDPR-article6 a ocp:Set ;
    odrl:profile ocp:odrl_regulatory_profile ;
    ocp:permission gdprcp:GDPR-article6-para1-perm1 . # JAP added -perm1

test:perm-test ocp:permission test:atom1 .

gdprcp:GDPR-article6-para1-perm1 odrl:action gdprcp:Process ;
  gdprcp:data gdprcp:PersonalData ;
  ocp:predicateConstraint
    [ odrl:leftOperand gdprcp:legalBasis ;
      odrl:operator odrl:isAnyOf ;
      odrl:rightOperand ( gdprcp:Consent
                          gdprcp:Contract
                          gdprcp:LegalObligation
                          gdprcp:VitalInterest
                          gdprcp:PublicInterest
                          gdprcp:ExerciseOfOfficialAuthority
                          gdprcp:LegitimateInterest )
    ] ;
  ocp:prohibition gdprcp:GDPR-article6-para1-perm1-pro1 .

test:isAnyOf-test
ocp:predicateConstraint
  [ odrl:leftOperand test:leftOperand ;
      odrl:operator odrl:isAnyOf ;
      odrl:rightOperand ( test:atom1
                                     Test:atom2 )
   ];
```

## Prohibition

```ttl
test:pro-test ocp:prohibition test:atom1 .

test:isA-test
 ocp:predicateConstraint
    [ odrl:leftOperand test:atom1 ;
      odrl:operator odrl:isA ;
      odrl:rightOperand test:atom2
    ] ;
```

## Dispensation
```ttl
test:pro-test ocp:dispensation test:atom1 .

gdprcp:GDPR-article6-para1-perm1-pro1-dis1 ocp:predicateConstraint
  [ odrl:leftOperand gdprcp:organisationType ;
    odrl:operator odrl:isA ;
    odrl:rightOperand gdprcp:PublicAuthority
  ] ,
  [ odrl:leftOperand gdprcp:purpose ;
    odrl:operator odrl:isA ;
    odrl:rightOperand gdprcp:PublicAuthorityTask
  ] .
```