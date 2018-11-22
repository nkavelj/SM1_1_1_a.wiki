Welcome to the SM1_1_1_a wiki!

function [ p ] = trafoparam_3d_7p( X,Z,p_ )
%TRAFOPARAM_3D_7P Summary of this function goes here
%   Detailed explanation goes here
x0=p_(1);
y0=p_(2);
z0=p_(3);
epsix=p_(4);
epsiy=p_(5);
epsiz=p_(6);
m=p_(7);

x=[];
y=[];

D=zeros(3,3);
D(1,1)=cos(epsiy)*cos(epsiz);
D(2,1)=cos(epsiy)*sin(epsiz);
D(3,2)=-sin(epsiy);
D(1,2)=sin(epsix)*sin(epsiy)*cos(epsiz)-cos(epsix)*sin(epsiz);
D(2,2)=sin(epsix)*sin(epsiy)*sin(epsiz)+cos(epsix)*cos(epsiz);
D(3,2)=sin(epsix)*cos(epsiy);
D(1,3)=cos(epsix)*sin(epsiy)*cos(epsiz)+sin(epsix)*sin(epsiz);
D(2,3)=cos(epsix)*sin(epsiy)*sin(epsiz)-sin(epsix)*cos(epsiz);
D(3,3)=cos(epsix)*cos(epsiy);

G=zeros(3,7);
for i=1:1:3
    G(i,(mod(i-1,3)+1))=1;
end
% So viele Zeilen wie Koordinaten, bei Bedarf loeschen oder ergaenzen
% (x'-x'0), (y'-y'0), (z'-z'0) ersetzen durch Zeilen von m*D*X

end

