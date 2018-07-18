We try to stick to our variable naming conventions to produce consistent code.

### Notes
- Where applicable, IDTxl uses SI units for all inputs
- Internally, all time-series data are handled in samples not some time
  interval, i.e. user input should be translated into sample
- In general, we speak of arrays when we want to denote any non-scalar variable

### IDTxl Variable and Function Names

**Measures**

-----------------
| ent | entropy |
| mi | mutual information |
| cmi | conditional mutual information |
| multi | multiinformation |
| lais | local active information storage |
| ais | active information storage |
| lte | local transfer entropy |
| te | transfer entropy |
| syn | synergistic information |
| unq | unique information |
| shd | shared information |

**Variable Types**

| variable | a random variable with realisations
| process | generic name for a series of variables with realisations over time
| sample | single realisation of a variable
| source(_set)
| target
| current_value
| past/history
| conditional | variable to be conditioned on (e.g. in CMI estimation)





single realisation of a variable in time
ordered series of realisations of some variable (e.g. a time series) that is investigated as source of information for a second, target variable (e.g. in TE estimation); may be a set of vectors
ordered series of realisations of some variable (e.g. a time series) that is investigated as target variable in TE estima- tion or other directed measures present sample to be predicted by past states/values (e.g. in AIS or TE estimation)
past values with respect to the current value/present of a time series (e.g. in TE or AIS estimation for time series)

