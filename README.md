## 1. deploy app
```bash
kubectl apply -f bookinfo.yaml
```

## 2. cek service book info
```bash
kubectl get service
```

## 3. cek pod book indo
```bash
kubectl get pod
```

## 4. verifikasi bahwa semuanya berfungsi normal
```bash
kubectl exec "$(kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}')" -c ratings -- curl -sS productpage:9080/productpage | grep -o "<title>.*</title>"
```

## 5. istio ingress gateway
- setelah berhasil deploy aplikasi bookinfo, aplikasi tersebut belum bisa diakses dari luar
- kita perlu membuat istio ingress gateway, yang berfungi untuk mengelola lalu lintas jaringan yang masuk ke arsitektur service mesh
```bash
kubectl apply -f bookinfo-gateway.yaml
```
- pastika tidak ada isu pada konfigurasi istio
```bash
istioctl analyze
```

## 6. Melihat IP & Port Istio Ingress Gateway
- Langkah selanjutnya adalah kita perlu mengetahui IP address dan port dari Istio Ingress Gateway
- kemudian simpan nilai-nilai tersebut ke environment variable untuk mempermudah pengaksesan aplikasi
```bash
minikube tunnel
```
- Perintah tersebut memulai proses Minikube tunnel yang akan mengirim traffic ke Istio Ingress Gateway Anda
- Proses ini akan memberikan kita sebuah external load balancer (EXTERNAL-IP) untuk Kubernetes service bernama istio-ingressgateway di dalam namespace istio-system
- Lantas, kita simpan nilai-nilai yang diperlukan ke dalam environment variable di terminal window sebelumnya (sambil proses minikube tunnel tetap berjalan di terminal window yang baru)
```bash
export INGRESS_HOST=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].port}')
export SECURE_INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="https")].port}')
```
- jika sudah pastikan IP address dan port untuk Istio Ingress Gateway sukses tersimpan ke tiap environment variable
```bash
echo "$INGRESS_HOST" "$INGRESS_PORT" "$SECURE_INGRESS_PORT"
```
- Lanjut, tentukan nilai untuk environment variable bernama GATEWAY_URLdari nilai IP address dan port Istio Ingress Gateway sebelumnya
```bash
export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT
```
- Cek apakah nilai IP address dan port untuk Istio Ingress Gateway sudah benar tersimpan pada GATEWAY_URL
```bash
echo "$GATEWAY_URL"
```
- Mari kita periksa apakah aplikasi Bookinfo sudah bisa diakses dari luar cluster. Mula-mula, ikuti perintah ini untuk mendapatkan alamat eksternal dari aplikasi Bookinfo
```bash
echo "http://$GATEWAY_URL/productpage"
```
- Kemudian, akses alamat tersebut via web browser. Pastikan halaman produk dari aplikasi Bookinfo tampil.

## 7. Request Routing
- buat destination rule untuk aplikasi bookinfo
- berkas tersebut mendefiniskan aturan perutean 
```bash
kubectl apply -f destination-rule-all.yaml
```
- periksa
```bash
kubectl get destinationrules
```
- merutekan semua traffic ke v1
- productpage diarahkan ke v1, reviews ke v1, ratings ke v1, dan details ke v1.
```bash
kubectl apply -f virtual-service-all-v1.yaml
``` 

## 8. Menerapkan Traffic Shifting
- sebelumnya kita sudah merutekan semua traffic untuk review service ke versi v1
- namun anda ingin mengatur traffic demi mengimplementasikan canary deployment
- artinya anda ingin agar review:v2 hanya diperkenalkan ke sebagian kecil user untuk menguji fitur
- jika berjalan mulus maka persentase traffic untuk review:v2 akan ditingkatkan bertahap, serta menghapus review:v1
- maka dari itu kita menggunakan traffic shifting (mengalihkan lalu lintas jaringan) dari satu versi untuk suatu service ke versi lainnya
```bash
kubectl apply -f virtual-service-reviews-90-10.yaml
```
- kalau sudah oke kita bisa shifting semua ke review:v2
```bash
kubectl apply -f virtual-service-reviews-v2.yaml
```
- katakanlah anda mengembangkan review:v3
```bash
kubectl apply -f virtual-service-reviews-v3.yaml
```
