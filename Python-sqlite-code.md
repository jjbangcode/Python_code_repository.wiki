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