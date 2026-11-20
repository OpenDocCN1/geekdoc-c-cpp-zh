```
vec3 ads(vec4 position, vec3 normal) {
    vec3 s = normalize(vec3(uLight.position - position));
    vec3 v = normalize(-position.xyz);
    vec3 r = reflect(-s, normal);
    float sn = dot(s, normal);
    vec3 ambient = uLight.ambient * uMaterial.ambient;
    vec3 diffuse = uLight.diffuse * uMaterial.diffuse *
        max(sn, 0.0);
    diffuse = clamp(diffuse, 0.0, 1.0);
    vec3 specular = (sn > 0.0) ? (uLight.specular *
        uMaterial.specular * pow(max(dot(r, v), 0.0),
        uMaterial.shininess)) : vec3(0.0);
    specular = clamp(specular, 0.0, 1.0);
    return clamp(ambient + diffuse + specular, 0.0, 1.0);
}

void main() {
    vec3 eyeNorm = normalize(uNormalMatrix * aNormal);
    vec4 eyePos = uModelViewMatrix * vec4(aPosition, 1.0);
    vColor = ads(eyePos, eyeNorm);
    gl_Position = uModelViewProjMatrix *
        vec4(aPosition, 1.0);
}
```