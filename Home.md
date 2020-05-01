## Visualisasi Informasi ( UTS )

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

### Manfaat dari visualisasi data diantaranya adalah:

Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
Membantu pengguna untuk menentukan keputusan.

**Framework yang digunakan pada visualisasi data ini adalah:**
1. Codeigniter v3.x.x (PHP Framework)
2. Uikit v3.x.x (UI Framework)
3. Google Charts (Visualization Framework)

**Syarat Pengembangan**
1. Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
2. PHP (otomatis tersedia jika menggunakan Xampp).
3. Mysql (otomatis tersedia jika menggunakan Xampp).

### Tahapan Visualisasi
1. Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi. Tabel dibawah ini merupakan contoh data row. Data row dapat berasal dari satu atau beberapa tabel dalam sql, API sebuah sistem atau dari file excel. Tahap pertama yang harus kita siapkan adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data. Contoh struktrur baris data adalah sebagai berikut:

|   nim   | gender |semester| ipk  |
| ------- | ------ | ------ | ---- |
| 0786373 |    L   |    3   | 3.25 |
| 0786374 |    P   |    3   | 3.45 |

Contoh problem statement berdasarkan baris data pada poin 1, misalnya: 
* Bagaimana rata-rata IPK berdasarkan semester ?
* Bagaimana perbandingan jumlah mahasiswa laki-laki dan perempuan ?
* Bagaimana perbandingan jumlah mahasiswa laki-laki dan perempuan berdasarkan semester ?
* Bagaimana perbandingan jumlah mahasiswa berdasarkan semester ?
* Bagaimana perbandingan jumlah mahasiswa berdasarkan rentang IPK tertentu ?

2. Membuat data tabel dalam format cross tabulation
Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

3. Menentukan teknik visualisasi
Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart

4. Menentukan layout
Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.

### Algoritma Konversi
berikut untuk membuatnya:
1. Buatlah variabel array C.
2. Lakukan perulangan untuk setiap data.
3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
4. Jika terdapat region yang sama dalam C maka jumlahkan unit.

Algoritma diatas kita konversi dalam PHP:
```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Visin extends CI_Controller {
	public function index()
	{
        $dataUrl=base_url('assets/sales.json');
        $dataStringJson=file_get_contents($dataUrl);
        $dataJson=json_decode($dataStringJson);
        $data=$dataJson[2]->data;
        //tabulasi data penjualan berdasarkan region
        $region=$this->region($data);
        echo json_encode($region);
        //$this->load->view('visin');
    }
    function region($data)
    {
        $result=array();
        foreach($data as $row)
        {
            if(isset($result[$row->Region]) == false)
            {
                $result[$row->Region]=$row->Units;
            }else{
                $units=$result[$row->Region];
                $result[$row->Region]=$units + $row->Units;
            }
        };
        return $result;
    }
}
```
fungsi yang bertugas untuk menggambar grafik adalah `drawchart(dataArray,type,container)`
Parameter pada fungsi drawChart() diantaranya adalah:
*  dataArray
Data dalam format Array yang diperoleh dari hasil parsing data yang diperoleh dari variabel PHP. Proses parsing data dilakukan menggunakan Javascript menggunakan fungsi JSON.parse().
*  type
Tipe chart yang digunakan (‘pie', ‘bar', ‘column')
*  container
Nama id dari elemen yang akan digunakan sebagai container grafik. Menampilkan data penjualan berdasarkan region dilakukan oleh kode berikut:
```javascript
 drawChart(region['dataArray'], 'pie','region');
```
**untuk menambah grafik berdasarkan problem statement pribadi sebagai berikut**
1. pertama - tama , update file visin.php di folder views
> menambah layout
```html
    <div>
	<div class="uk-card uk-card-default uk-card-small uk-card-body" >
		<h3 class="uk-card-title">Pendapatan Rata-Rata perbulan</h3>
			<div id="rerata" style="height:350px;"></div>
     </div>
	</div>
     <div>
	<div class="uk-card uk-card-default uk-card-small uk-card-body" >
		<h3 class="uk-card-title">Rata Rata penjualan per barang</h3>
			<div id="barang" style="height:350px;"></div>
	</div>
    </div>
```
> panggil function dari controller yang sudah di buat di file Visin.php
```javascript
var rerata=[];
var barang=[];

rerata['dataStr'] = '<?php echo $rerata;?>';
rerata['dataArray'] = JSON.parse(rerata['dataStr']);
barang['dataStr'] = '<?php echo $barang;?>';
barang['dataArray'] = JSON.parse(barang['dataStr']);

drawChart(rerata['dataArray'],'stepped','rerata');
drawChart(barang['dataArray'],'line','barang');
```
> tambahkan API google chart
```javascript
if(type == 'stepped')
	{
		var chart = new google.visualization.SteppedAreaChart(document.getElementById(container));
	}
if(type == 'line')
	{
		var chart = new google.visualization.LineChart(document.getElementById(container));
	}
```
2. update file Visin.php di folder controller
> tambahkan fungsi untuk alogritma cross tabulasi nya
```php
function rerata($data)
{
	$result=array();
	foreach($data as $row)
    	{
            //mengambil data tanggal
		$time=strtotime($row->OrderDate);
		$bulan=date('n',$time);
		$tahun=date('Y',$time);          
		if(isset($result[$tahun]) == false)
		{
			$result[$tahun][$bulan]=(int)$row->Total;                
		}else{
			if(isset($result[$tahun][$bulan]) == false)
				{
					$result[$tahun][$bulan]=(int)$row->Total;
				}else{
					$result[$tahun][$bulan]=$result[$tahun][$bulan]+ (int) $row->Total;
				}
			}
	}; 
	//mengkonversi index data $result kedalam array  
	$keys=array_keys($result);
		
	//membuat data inisial
	$tabs=[['Bulan']];
		
	//menambahkan header data sesuai dengan tahun yang ditemukan
	foreach($keys as $row)
	{
		array_push($tabs[0],(string)$row);
	}
	
	//membuat data bulan dalam satu tahun
	$bulan=['Jan','Feb','Mar','Apr','Mei','Jun','Jul','Agu','Sep','Okt','Nop','Des'];
		
	//memasukkan data penjualan bulanan kedalam tabulasi
	for($i=1; $i<=12; $i++)
	{
		$dt=[$bulan[$i-1]];
		foreach($keys as $row)
	{
		array_push($dt,(int)$result[$row][$i]);
	}
		array_push($tabs,$dt);
	}
	return json_encode($tabs);   
}
```
```php
function barang($data)
{
	$result=array();
	foreach ($data as $row)
	{
		if(isset($result[$row->Item]) == false)
		{
			$result[$row->Item]=$row->Units;
		}else{
			$units = $result[$row->Item];
			$result[$row->Item]=$units + $row->Units;
		}
	};
	//konversi ke dalam format tabulasi
	$keys=array_keys($result);
	$tabs=[['Item','Units']];
	foreach ($keys as $row)
	{
		$dt = [$row,$result[$row]];
		array_push($tabs,$dt);
	}
	return json_encode($tabs);
}
```
> tambahkan fungsi yang sudah di buat ke dalam variabel output
```php
$output['rerata']=$this->rerata($data);
$output['barang']=$this->barang($data);
```
3. Selesai
### Hasil grafik dari problem statement yang sudah dibuat
![3](https://user-images.githubusercontent.com/55679132/80791694-9f3e6380-8bbc-11ea-926c-f81482fea61a.PNG)

> **grafik problem statement dari materi**
![1](https://user-images.githubusercontent.com/55679132/80791689-9c437300-8bbc-11ea-9f21-94cedad15a75.PNG)
![2](https://user-images.githubusercontent.com/55679132/80791692-9ea5cd00-8bbc-11ea-9f22-7691b65b65eb.PNG) 

