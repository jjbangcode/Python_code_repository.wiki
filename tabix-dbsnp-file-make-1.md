### 1. data example
	1	1385251551	1	10134	ACCCTAACCCTAAC	A
	1	1303755152	1	10135	CCCTAA	C
	1	1346539515	1	10137	C	G

### 2. python code
	import sys
	import os
	import gzip

	re = open('/home/starjjbang/Storage/part1/genome_database/dbsnp/1_db_snp_150_GRCH37_id_search.bed','w')
	re1 = open('/home/starjjbang/Storage/part1/genome_database/dbsnp/2_db_snp_150_GRCH37_id_search.bed','w')
	f = open('/home/starjjbang/Storage/part1/genome_database/dbsnp/00-All.vcf','r') 
	for f_line in f:
		f_sp  = f_line.strip().split('\t')
		if f_line[0] != "#":
			if f_line[0] !='MT':
				rs_id = f_sp[7].split(';')[0].split('=')[1].strip()
				a =  [f_sp[0],rs_id,f_sp[0] ,f_sp[1],f_sp[3],f_sp[4]]
				re.write('\t'.join(a) + '\n')
			b = ['rs',rs_id,f_sp[0] ,f_sp[1],f_sp[3],f_sp[4]]
			re1.write('\t'.join(b) + '\n')
		else:
			print f_sp
	re.close()
	re1.close()


### 3. tabix code 
	sort -k1,1 -k2,2 -V -s 1_db_snp_150_GRCH37_id_search.bed > 2_sort_dbsnp.txt
	bgzip 2_sort_dbsnp.txt 
	tabix -C -s 1 -b 2 -e 2 2_sort_dbsnp.txt.gz 


