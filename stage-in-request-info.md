
* request line
  * request method: u$method nginx:$request_method node:req.method
  * pathname: u$pathname nginx:$document_uri node:req.url.pathname
  * query string: u$qstr nginx:$query_string node:req.url.query
* headers
  * end-to-end headers
  * hop-to-hop headers
  * cookies
* access path info
  * client ip: a$caddr nginx:$remote_addr
  * client port: a$cport nginx:$remote_port
  * server ip/port/name
  * dispatcher_cfg oslot cslot