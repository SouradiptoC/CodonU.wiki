# Analyzer

The analyzer package is designed for data analyzing as the name suggests. This is the documentation for the analyzer package.
Functions available here:

- [calculate_rscu](#calculate_rscu)
- [calculate_cai](#calculate_cai)
- [calculate_cbi](#calculate_cbi)
- [calculate_enc](#calculate_enc)

# Detailed Description of Functions

More detailed usage description are provided below.

### `calculate_rscu`

Calculates rscu values for each codon. It is inspired by the works of Sharp and Li (1987). For
details [click here](https://doi.org/10.1093/nar/15.3.1281).

- `records`: The generator object containing sequence object
- `genetic_code_num`: Genetic table number for codon table
- `min_len_threshold`: Minimum length of nucleotide sequence to be considered as gene
- `gene_analysis`: Option if gene analysis (True) or genome analysis (False) (optional)

The function returns dictionary containing codon and rscu value pairs, if `gene_analysis` is false. Else will return the
dictionary containing gene name and the dictionary which contains codon and rscu value pairs.

### `calculate_cai`

Calculates codon adaptation index values for each codon. It is inspired by the works of Sharp and Li (1987). For
details [click here](https://doi.org/10.1093/nar/15.3.1281).

- `records`: The generator object containing sequence object
- `genetic_code_num`: Genetic table number for codon table
- `min_len_threshold`: Minimum length of nucleotide sequence to be considered as gene
- `gene_analysis`: Option if gene analysis (True) or genome analysis (False) (optional)

The function returns dictionary containing codon and cai value pairs, if `gene_analysis` is false. Else will return the
dictionary containing gene name and the dictionary which contains codon and cai value pairs.

### `calculate_cbi`

Calculates codon bias index values for each amino acid. It is inspired by the works of Bennetzen and Hall (1982). For
details [click here](https://doi.org/10.1016/S0021-9258(19)81068-2).

- `records`: The generator object containing sequence object
- `genetic_code_num`: Genetic table number for codon table
- `min_len_threshold`: Minimum length of nucleotide sequence to be considered as gene
- `gene_analysis`: Option if gene analysis (True) or genome analysis (False) (optional)

The function returns dictionary containing amino acid and cbi value, optimal codon pairs, if `gene_analysis` is false.
Otherwise, it will return the dictionary containing the gene name and the dictionary containing amino acid and cbi value,
optimal codon pairs.

### `calculate_enc`

Calculates effective number of codons value for a given sequences. It is inspired by the works of Wright (1989). For
details [click here](https://doi.org/10.1016/0378-1119(90)90491-9). Some revisions to the original method have been done
for certain classes of
protein based on the works of Fuglsang (2004). For details [click here](https://doi.org/10.1016/j.bbrc.2004.03.138).

- `records`: The generator object containing sequence object
- `genetic_code_num`: Genetic table number for codon table
- `min_len_threshold`: Minimum length of nucleotide sequence to be considered as gene
- `gene_analysis`: Option if gene analysis (True) or genome analysis (False) (optional)

The function returns the effective number of codons value for given sequence if `gene_analysis` is false. Else it will
return a dictionary containing gene number and corresponding ENc value