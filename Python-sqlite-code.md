### 1.sqlite code
	import sqlite3
        conn = sqlite3.connect(t_name)
	c = conn.cursor()
	c.execute("SELECT name FROM sqlite_master WHERE type='table';")
        re_dat = c.fetchall()
        if not re_dat:
		re.write( '\t'.join(f_sp + ['NA']) + '\n')
	else:
		for r_line in re_dat:
			r1_line = [str(x) for x in r_line]
			re.write('\t'.join(f_sp +[r1_line[-1]]) + '\n')


###ref : https://docs.python.org/ko/3/library/sqlite3.html

### 1.SIFT score mapping 
	Site : ftp://ftp.jcvi.org/pub/data/sift/Human_db_37_ensembl_63/
	- code- 
	import sqlite3
	def find_table_name(dat,pos_dat):
		table_pos = []
		for line in dat:
			table_pos.append(line[0].split('_')[1])
			table_pos.append(line[0].split('_')[2])

		a = [x for x in range(0,len(table_pos),2)]
		b = [x for x in range(1,len(table_pos)+1,2)]

		pos = f_sp[1]
		table_name = ''
		for i in range(0,len(a)):
			#print f_sp, chr, table_pos[a[i]],table_pos[b[i]]
			if (int(table_pos[a[i]]) < int(pos)):
				if(int(pos) < int(table_pos[b[i]]) ):
					table_name =  '_'.join(['chr' + chr,table_pos[a[i]],table_pos[b[i]]])
		return table_name


	f = open('/home/starjjbang/Storage/part1/SAAVpedia/test_result/20190312_SNV_val/2_20190312_sort_unique_variant_list.txt','r')
	#['17', ' 76799928', ' 76799928', 'C', 'T', 'NA;NA']

	re = open('/home/starjjbang/Storage/part1/SAAVpedia/test_result/20190312_SNV_val/3_20190314_SIFT_mapping.txt','w')
	for f_line in f.xreadlines():
		f_sp = f_line.strip().split('\t')
		chr = f_sp[0]
		t_name = '/home/starjjbang/Storage/part1/score_data/Human_CHR' + chr + '.sqlite'
		conn = sqlite3.connect(t_name)
		c = conn.cursor()
		c.execute("SELECT name FROM sqlite_master WHERE type='table';")
	
		pos = f_sp[1]
		ref_seq = f_sp[3]
		alt_seq = f_sp[4]
		f_dir = '/home/starjjbang/Storage/part1/score_data/Human_CHR' + chr + '.sqlite'
		q = "select CHR,COORD1,NT1,NT2,SNP,AA1,AA2,SCORE from "
		q1 = q + find_table_name(c.fetchall(),pos) + " where COORD1=" + pos + " and NT1 = '" + ref_seq  + "' and NT2='" + alt_seq + "'" 
		#print f_sp
	
		if f_sp[0] != 'MT':
			c.execute(q1)
		re_dat = c.fetchall()

		if not re_dat:
			re.write( '\t'.join(f_sp + ['NA']) + '\n')
		else:
			for r_line in re_dat:
				r1_line = [str(x) for x in r_line]
				re.write('\t'.join(f_sp +[r1_line[-1]]) + '\n')
re.close()

