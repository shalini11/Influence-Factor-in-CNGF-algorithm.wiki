%%%% MATLAB CODE %%%%

`clc`

`clear all`

`b=load('facebook.dat');`

`data=[b(:,1) b(:,2)];`

`n=size(data,1);`

`q=max(data,[],1);`

`p=max(q);`

`A=sparse(p,p);`

`for i=1:n`

        A(data(i,2),data(i,1))=A(data(i,2),data(i,1))+1;
`end`


`S=sparse(A);`

`for i=1:p`

      S(i,i)=0;

`end`


`M=sum(S,2);`

`M=1./M;`

`M(M==Inf)=0;`

`gh=find(M~=0 & M~=1);`

`rt=length(gh);`

`for i=1:rt`

    S(gh(i),:)=S(gh(i),:)*M(gh(i));
`end`

`[ab, cd]=find(S~=0);`

`df=length(ab);`

`X=sparse(p,p);`

`for i=1:df`

     X(ab(i), cd(i))=1;
     X(cd(i), ab(i))=1;
`end`

`[n1, n2]=find(X==1);`

`k1=length(n1);`

`k2=length(n2);`

`New_X=X;`

`New_A=S;`

`k=0;`

`while k<68521`

    i=randi(k1);
    j=randi(k2);
    if(i~=j)
        New_X(n1(i),n2(j))=0;
        New_X(n2(j),n1(i))=0;
        New_A(n1(i),n2(j))=0;
        New_A(n2(j),n1(i))=0;
        k=k+1;
   `end`
`end`

`deg = sparse(1,p);`

`[ef, mn]=find(New_X==1);`

`[efe, mnm]=find(New_A~=0);`

`pq=length(ef);`

`for i=1:pq`

    if (ef(i)~=mn(i))
        deg(ef(i))=deg(ef(i))+1;
    end

`end`

`x1=p;`

`sim=sparse(x1,x1);`

`sim1=sparse(x1,x1);`

`parfor k = 1:x1`

    for l = 1:x1

        if(k==l || New_X(k,l)==1|| New_A(k,l)~=0)
            continue;
        end
        
        v1=ef(mn==k);
        v2=ef(mn==l);
        extracted1=intersect(v1, v2);
        
        v11=mnm(efe==k);
        v21=efe(mnm==l);
        extracted_temp2=intersect(v11, v21);
        
        v12=mnm(efe==l);
        v22=efe(mnm==k);
        extracted2=horzcat(extracted_temp2, intersect(v12, v22)');
        m_1=length(extracted1);
        m_2=length(extracted2);
        
        if (m_1~=0)
            f=zeros(1,m_1);
            for i = 1:m_1
               
                for j=1:m_1
                    
                    if(i==j)
                        continue;
                    end
                    
                    f(i)=f(i)+New_X(extracted1(i),extracted1(j));
                end
                
            end
            sim=sim+sparse(k,l,sum(f./log(deg(extracted1))),x1,x1);
        end
        if (m_2==0)
            continue;
        end
        f1=zeros(1,m_2);
        for i = 1:m_2
            
            for j=1:m_2
                
                if(i==j)
                    continue;
                end
                f1(i)=f1(i)+New_A(extracted2(i),extracted2(j));
            end
            
        end
        sim1 = sim1+ sparse(k,l,sum(f1./log(deg(extracted2))),x1,x1);
        
    end
`end`


`min_sim = min(min(sim));`

`max_sim = max(max(sim));`

`res_A2=sparse(x1,x1);`

`j=1;`

`for i=min_sim:(max_sim-min_sim)/100:max_sim `

`tp=0;`

`tn=0;`

`fp=0;`

`fn=0;`

    parfor k= 1:x1

        for  l= 1:x1

            if(sim(k,l)> i)
		
                    if(X(k,l)==1) tp=tp+1;
		
                    else fp=fp+1;
                	end
	
            else
                if(X(k,l)==0) tn=tn+1;
                else fn=fn+1;
                end
            end
            

        end

    end
`acc_X(j)= (tp+tn)/(tp+fn+fp+tn);`

`j=j+1;`

`end`

`j=1;`

`min_sim1=min(min(sim1));`

`max_sim1=max(max(sim1));`

`for i=min_sim1:(max_sim1-min_sim1)/100:max_sim1`
  
`tp1=0;`

`tn1=0;`

`fp1=0;`

`fn1=0;`

    `parfor k= 1:x1`

        for  l= 1:x1
            
            if(sim1(k,l)> i)		
                    if(S(k,l)~=0) tp1=tp1+1;
		
                    else fp1=fp1+1;
                    end
	
            else
                    if(S(k,l)==0) tn1=tn1+1;
                    else fn1=fn1+1;
                    end
               
            
            end
        end

    end

`acc1_S(j)= (tp1+tn1)/(tp1+fn1+fp1+tn1);`

`j=j+1;`

`end`




