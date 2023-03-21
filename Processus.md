```mermaid
stateDiagram-v2
    création : Dossier en cours de création
    complété : Dossier complété
    complet : Dossier complet
    proposition : Date d'entretien proposé
    entretien : En attente de l'entretien
    attente_candidat : En attente du retour du candidat
    attente_recrutement : En attente du retour du recrutement
    cloture : Dossier clôturé
    attente_creation : En attente de la création des accès
    creation_acces : Accès créé
    attente_formation : En attente de l'ajout des compétences
    refus : Candidature refusée

    state is_complet <<choice>>
    state accepted_date <<choice>>
    state is_present <<choice>>
    state is_confirmed <<choice>>
    state is_accepted <<choice>>
    state besoin_formation <<choice>>

    
    state reflexion <<fork>>
    state accepte <<join>>
    
    [*] --> création
    création --> complété
    complété --> is_complet
    is_complet --> création : Incomplet
    is_complet --> complet : Complet
    complet --> proposition
    complet --> refus
    refus --> cloture
    proposition --> accepted_date
    accepted_date --> entretien : Accepté
    accepted_date --> complet : Refusé
    entretien --> is_present
    is_present --> complet : Absent
    is_present --> reflexion : Présent
    reflexion --> attente_candidat
    reflexion --> attente_recrutement
    attente_candidat --> is_confirmed
    is_confirmed --> cloture : Ne confirme pas
    is_confirmed --> accepte : Confirme
    attente_recrutement --> is_accepted
    is_accepted --> refus : Refus du recrutement
    is_accepted --> accepte : Validation du recrutement
    accepte --> attente_creation
    attente_creation --> creation_acces
    creation_acces --> besoin_formation
    besoin_formation --> attente_formation : Compétences à créer
    besoin_formation --> cloture : Pas de compétences à créer
    attente_formation --> cloture
    cloture --> [*]
```