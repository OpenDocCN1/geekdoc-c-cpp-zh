```
172. iterator end() const {return Ptr + Length;}
173.
174. Elem&operator[](size_t I) const {return
175. Ptr[I];}
176. ElemTy *data() const {return Ptr;}
177. size_t size() const {return Length;}
178.
179. size_t sizeInBytes() const {return Length *
180. sizeof( ElemTy );}
181. void *ptr() const {return (void*)Ptr;}
182. private:
183. ElemTy *Ptr;
184. size_t Length;
185. };
186.
187. template<typename ElemTy>
188. struct ValuePrintTraits {
189. static void print(std::ostream &OS, const
190. ElemTy &V);
191.
192. template<typename ElemTy>
193. struct ValuePrintTraits<const ElemTy> {
194. static void print(std::ostream &OS, const
195. ValuePrintTraits<ElemTy>::print(OS, V);
196. }
197.
198. template<>
199. struct ValuePrintTraits<uint32_t> {
200. static void print(std::ostream &OS,
201. uint32_t V) {
202. V = ((uint8_t)(V) << 24) |
203. ((uint8_t)(V >> 8) << 16) |
204. ((uint8_t)(V >> 16) << 8) |
205. OS << std::setw(8) << std::setfill('0') <<
206. std::hex << V;
207. }
208. template<>
209. struct ValuePrintTraits<uint8_t> {
```