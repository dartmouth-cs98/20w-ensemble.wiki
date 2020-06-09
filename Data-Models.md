# Ensemble Data Models


### Objects
```jsonld=
UserInstrument {
    Violin,
    Piano,
    Clarinet,
    Trumpet, 
    Cello, 
    ...
}

EnsembleMemberInstrument {
    Violin,
    Viola,
    Cello,
    Clarinet,
    Bassoon,
    ...
}

EnsembleMemberPart {
    FirstViolin,
    SecondViolin,
    Viola,
    Cello,
    Bass,
    Winds,
    ...
}

Orchestra {
    JazzEnsemble,
    ViennaPhil,
    RockBand,
    StringQuartet,
    ...
}

Hall {
    WaltDisney,
    Carnegie,
    JazzBar,
    ...
}

user {
    pieces: [],
    instrument: UserInstrument,
    
}

performanceManager {
    audience: int,
    orchestra: Orchestra, 
    hall: Hall, 
}

ensembleMember {
    part: EnsembleMemberPart,
    instrument: EnsembleMemberInstrument,
    model,
    
}