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

####python code searching
	#dbsnp mapping
	import os
	import sys
	import itertools
	import subprocess
	#['rs', '768423188', '22', '22724324', 'A', 'C,G', 'rs768423188', '', 'N', 'D',
	#print seq_check('N','D','A','G')
	db_dir = '/home/starjjbang/Storage/part1/genome_database/dbsnp/'
	f_dir = '/home/starjjbang/Storage/part1/SAAVpedia/test_result/20190312_SNV_val/2_SAAV_pos.txt'
	re_dir = /home/starjjbang/Storage/part1/SAAVpedia/test_result/20190329_variant_mapping_result/tmp/'
	re = open(re_dir + '3_20190321_genome_SAAV_pos.txt','w')
	f = open(f_dir,'r')
	for f_line in f.xreadlines():
	f_sp = f_line.strip().split('\t')
	
	if f_sp[0] == 'CHR':
		re.write('\t'.join(f_sp) + '\n')
	else:
		a = []
		if len(f_sp[5]):
			q1 = 'tabix '  + db_dir + '3_sort_dbsnp.txt.gz '
			q2 = 'rs:' + f_sp[5].strip('rs') + '-' + f_sp[5].strip('rs')
			output = subprocess.check_output(q1 + q2, shell=True)
			o_sp = output.strip().split('\t')
			if len(output) > 0:
				for s_line in o_sp[5].split(','):
					key = ';'.join([f_sp[10],f_sp[11],o_sp[4],s_line])
					if key in k:
						a =  o_sp[2:4] + [o_sp[4],s_line]+ f_sp[5:7] + f_sp[10:]
					else:
						a =  o_sp[2:4] + [o_sp[4],'NM_' + s_line]+ f_sp[5:7] + f_sp[10:]
			else:
				a =  ['NA','NA','NA','NM'] + f_sp[5:7] + f_sp[10:]
		else:
			a =  ['NA','NA','NA','NM']+ f_sp[5:7] + f_sp[10:]
		re.write('\t'.join(a) + '\n')

