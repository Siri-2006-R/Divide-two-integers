# Divide-two-integers
class Solution(object):     def divide(self,a,b):      if a==-2**31 and b==-1:return 2**31-1      s=(a&lt;0)^(b&lt;0)      a,b=abs(a),abs(b)      r=0      while a>=b:       t,c=b,1       while a>=t&lt;&lt;1:t&lt;&lt;=1;c&lt;&lt;=1       a-=t;r+=c      return -r if s else r
