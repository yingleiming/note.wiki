## 1.ie的显示有几种模式，在html文档的开始部分声明<!DOCTYPE ….>

如果声明为strict模式，ie以w3c的方式显示文档，而w3c的标准里面<img />默认是一个inline的标签，除非自己显式的声明为 block.

## 2.那个空隙是ie针对盒模型默认的line-height和font-size. 给img desplay:block;虽然能解决问题,但没从结构上来考虑.可谓治标不治本.

更多信息请查看IT技术专栏

更多信息请查看网页制作
`		<div>`
			`<ul>`
				`<li><img src="images/katoo_1.jpg"/></li>`
				`<li><img src="images/katoo_2.jpg"/></li>`
				`<li><img src="images/katoo_3.jpg"/></li>`
			`</ul>`
			`<ul>`
				`<li><img src="images/katoo_3.jpg"/></li>`
				`<li><img src="images/katoo_2.jpg"/></li>`
				`<li><img src="images/katoo_1.jpg"/></li>`
			`</ul>`
		`</div>`
