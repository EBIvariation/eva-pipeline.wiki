The database used to store the variation data is [MongoDB](https://www.mongodb.com). The schema is comprised of 2 collections which will be described by example.

## Variants

```
{
        "_id" : "1_14147_T_C",
        "chr" : "1",
        "start" : 14147,
        "files" : [
                {
                        "fid" : "ERZ312859",
                        "sid" : "PRJEB14378",
                        "attrs" : {
                                "PR" : "",
                                "src" : BinData(0,"H4sIAAAAAAAAADPkNDQxNDHnDHFy9zQAATPOEE5nTj0gDAgCAB7kZJgdAAAA")
                        },
                        "fm" : "GT",
                        "samp" : {
                                "def" : "0/0",
                                "-1/-1" : [
                                        3,
                                        4,
                                        8,
                                        11,
                                        12,
                                        13,
                                        15,
                                        16,
                                        18
                                ],
                                "1/1" : [
                                        5,
                                        14
                                ]
                        }
                },
                {
                        "fid" : "ERZ123186",
                        "sid" : "PRJEB10964",
                        "attrs" : {
                                "QUAL" : "255.0",
                                "CNV" : "8",
                                "TA" : "Synonymous",
                                "TCO" : "428.1",
                                "TGN" : "LOC_Os01g01030",
                                "TID" : "LOC_Os01g01030.1",
                                "src" : BinData(0,"H4sIAAAAAAAAADPkNDQxNDHn1OMM4XTmNDI1BbKc/cJsLaxDHG2DK/Py8ypz80uLrUOc/W1NjCz0DK1D3P1sffyd4/2LDQzTDQwNjA2sQzxd0IT0DAEoRmL1WQAAAA==")
                        },
                        "fm" : "GT:GL:GP:GQ:DP:AAC:LP",
                        "samp" : {
                                "-1/-1" : [
                                        0,
                                        22,
                                        26
                                ],
                                "def" : "0/0",
                                "1/1" : [
                                        34,
                                        37,
                                        38,
                                        43,
                                        46,
                                        48,
                                        49,
                                        50,
                                        53,
                                        54,
                                        59,
                                        60,
                                        63,
                                        68,
                                        69,
                                        70,
                                        79,
                                        82,
                                        88
                                ],
                                "0/1" : [
                                        33,
                                        40,
                                        81
                                ]
                        }
                }
        ],
        "ids" : [ "TBGI000006" ],
        "type" : "SNV",
        "end" : 14147,
        "len" : 1,
        "ref" : "T",
        "alt" : "C",
        "_at" : {
                "chunkIds" : [
                        "1_14_1k",
                        "1_1_10k"
                ]
        },
        "hgvs" : [
                {
                        "type" : "genomic",
                        "name" : "1:g.14147T>C"
                }
        ],
        "st" : [
                {
                        "maf" : 0.1818181872367859,
                        "mgf" : 0,
                        "mafAl" : "C",
                        "mgfGt" : "0/1",
                        "missAl" : 18,
                        "missGt" : 9,
                        "numGt" : {
                                "0/0" : 9,
                                "1/1" : 2,
                                "-1/-1" : 9
                        },
                        "cid" : "ALL",
                        "sid" : "PRJEB14378",
                        "fid" : "ERZ312859"
                },
                {
                        "maf" : 0.20297029614448547,
                        "mgf" : 0.029702970758080482,
                        "mafAl" : "C",
                        "mgfGt" : "0/1",
                        "missAl" : 6,
                        "missGt" : 3,
                        "numGt" : {
                                "0/1" : 3,
                                "1/1" : 19,
                                "0/0" : 79,
                                "-1/-1" : 3
                        },
                        "cid" : "ALL",
                        "sid" : "PRJEB10964",
                        "fid" : "ERZ123186"
                }
        ],
        "annot" : {
                "ct" : [
                        {
                                "ensg" : "OS01G0100400",
                                "enst" : "OS01T0100400-01",
                                "codon" : "Tta/Cta",
                                "strand" : "+",
                                "bt" : "protein_coding",
                                "cDnaPos" : 1335,
                                "cdsPos" : 1282,
                                "aaPos" : 428,
                                "aaChange" : "L",
                                "so" : [
                                        1819
                                ]
                        },
                        {
                                "ensg" : "OS01G0100200",
                                "enst" : "OS01T0100200-01",
                                "codon" : "-",
                                "strand" : "+",
                                "bt" : "protein_coding",
                                "aaChange" : "-",
                                "so" : [
                                        1632
                                ]
                        },
                        {
                                "ensg" : "OS01G0100500",
                                "enst" : "OS01T0100500-01",
                                "codon" : "-",
                                "strand" : "+",
                                "bt" : "protein_coding",
                                "aaChange" : "-",
                                "so" : [
                                        1631
                                ]
                        },
                        {
                                "ensg" : "EPlOSAG00000007463",
                                "enst" : "EPlOSAT00000008851",
                                "codon" : "-",
                                "strand" : "-",
                                "bt" : "ncRNA",
                                "aaChange" : "-",
                                "so" : [
                                        1632
                                ]
                        },
                        {
                                "ensg" : "OS01G0100300",
                                "enst" : "OS01T0100300-00",
                                "codon" : "-",
                                "strand" : "-",
                                "bt" : "protein_coding",
                                "aaChange" : "-",
                                "so" : [
                                        1631
                                ]
                        },
                        {
                                "ensg" : "OS01G0100100",
                                "enst" : "OS01T0100100-01",
                                "codon" : "-",
                                "strand" : "+",
                                "bt" : "protein_coding",
                                "aaChange" : "-",
                                "so" : [
                                        1632
                                ]
                        },
                        {
                                "ensg" : "OS01G0100466",
                                "enst" : "OS01T0100466-00",
                                "codon" : "-",
                                "strand" : "-",
                                "bt" : "protein_coding",
                                "aaChange" : "-",
                                "so" : [
                                        1631
                                ]
                        }
                ],
                "xrefs" : [
                        {
                                "id" : "OS01T0100500-01",
                                "src" : "ensemblTranscript"
                        },
                        {
                                "id" : "EPlOSAT00000008851",
                                "src" : "ensemblTranscript"
                        },
                        ...
                        {
                                "id" : "EPlOSAG00000007463",
                                "src" : "ensemblGene"
                        },
                        {
                                "id" : "OS01G0100100",
                                "src" : "ensemblGene"
                        }
                ]
        }
}
```

## Files
TO DO