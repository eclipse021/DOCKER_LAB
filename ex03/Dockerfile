FROM nginx

#공식 문서 참조
COPY webapp /usr/share/nginx/html
#COPY conf/nginx.conf /etc/nginx/nginx.conf # 공식 문서 참조
# 그러나 /etc/nginx/nginx.conf를 둘러보 결과 자세한 결정은 default.conf에 있다고 판단해
COPY conf/nginx.conf /etc/nginx/conf.d/default.conf

ENTRYPOINT ["nginx", "-g", "daemon off;"]

